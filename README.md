<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Шахматы</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    padding: 16px;
    background: #1e2227;
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    user-select: none;
    -webkit-user-select: none;
  }
  #status {
    margin: 0 0 14px 0;
    font-size: 20px;
    font-weight: 600;
    letter-spacing: 0.5px;
    text-align: center;
  }
  #board {
    display: grid;
    grid-template-columns: repeat(8, 1fr);
    grid-template-rows: repeat(8, 1fr);
    width: 96vmin;
    height: 96vmin;
    max-width: 460px;
    max-height: 460px;
    border-radius: 12px;
    overflow: hidden;
    border: 4px solid #11161b;
    box-shadow: 0 12px 32px rgba(0,0,0,0.55);
  }
  .square {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 6.2vmin;
    line-height: 1;
    cursor: pointer;
    position: relative;
    transition: background 0.15s ease;
  }
  @media (min-width: 500px) {
    .square { font-size: 42px; }
  }
  .light { background: #eeeed2; }
  .dark  { background: #769656; }
  .selected { box-shadow: inset 0 0 0 4px #f6f669; }
  .legal::after {
    content: '';
    position: absolute;
    width: 26%;
    height: 26%;
    background: rgba(0,0,0,0.22);
    border-radius: 50%;
  }
  .white-piece {
    color: #ffffff;
    text-shadow: 0 1px 2px rgba(0,0,0,0.85), 0 0 1px #000;
  }
  .black-piece {
    color: #1b1b1b;
    text-shadow: 0 1px 1px rgba(255,255,255,0.35);
  }
  button {
    margin-top: 16px;
    padding: 12px 28px;
    font-size: 18px;
    font-weight: 600;
    border-radius: 10px;
    border: none;
    background: #769656;
    color: white;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
  }
  button:active { transform: scale(0.97); }
</style>
</head>
<body>
<div id="status">Ход белых</div>
<div id="board"></div>
<button onclick="restart()">Новая игра</button>

<script>
const WHITE_PIECES = {K:'♚', Q:'♛', R:'♜', B:'♝', N:'♞', P:'♟'};
const BLACK_PIECES = {k:'♚', q:'♛', r:'♜', b:'♝', n:'♞', p:'♟'};

let board = [
  ['r','n','b','q','k','b','n','r'],
  ['p','p','p','p','p','p','p','p'],
  ['.','.','.','.','.','.','.','.'],
  ['.','.','.','.','.','.','.','.'],
  ['.','.','.','.','.','.','.','.'],
  ['.','.','.','.','.','.','.','.'],
  ['P','P','P','P','P','P','P','P'],
  ['R','N','B','Q','K','B','N','R'],
];
let whiteTurn = true;
let selected = null;
let legalTargets = [];
let enPassantTarget = null;
let gameOver = false;

function isWhite(p) { return p === p.toUpperCase(); }

function pathClear(fr, fc, tr, tc) {
  const dr = tr - fr, dc = tc - fc;
  const sr = dr === 0 ? 0 : (dr > 0 ? 1 : -1);
  const sc = dc === 0 ? 0 : (dc > 0 ? 1 : -1);
  let r = fr + sr, c = fc + sc;
  while (r !== tr || c !== tc) {
    if (board[r][c] !== '.') return false;
    r += sr; c += sc;
  }
  return true;
}

function canMove(fr, fc, tr, tc) {
  if (tr < 0 || tr > 7 || tc < 0 || tc > 7) return false;
  const piece = board[fr][fc];
  const target = board[tr][tc];
  if (piece === '.') return false;
  if (target !== '.' && isWhite(piece) === isWhite(target)) return false;
  const dr = tr - fr, dc = tc - fc;
  const adr = Math.abs(dr), adc = Math.abs(dc);

  if (piece === 'P' || piece === 'p') {
    const dir = piece === 'P' ? -1 : 1;
    const startRow = piece === 'P' ? 6 : 1;
    if (dc === 0 && dr === dir && target === '.') return true;
    if (dc === 0 && dr === 2*dir && fr === startRow && target === '.' && board[fr+dir][fc] === '.') return true;
    if (adc === 1 && dr === dir && target !== '.') return true;
    if (adc === 1 && dr === dir && target === '.' && enPassantTarget && enPassantTarget[0] === tr && enPassantTarget[1] === tc) return true;
    return false;
  }
  if (piece === 'N' || piece === 'n') return (adr === 2 && adc === 1) || (adr === 1 && adc === 2);
  if (piece === 'B' || piece === 'b') return adr === adc && adr > 0 && pathClear(fr, fc, tr, tc);
  if (piece === 'R' || piece === 'r') return (dr === 0 || dc === 0) && (adr + adc > 0) && pathClear(fr, fc, tr, tc);
  if (piece === 'Q' || piece === 'q') return ((adr === adc && adr > 0) || ((dr === 0 || dc === 0) && adr + adc > 0)) && pathClear(fr, fc, tr, tc);
  if (piece === 'K' || piece === 'k') return adr <= 1 && adc <= 1 && (adr + adc > 0);
  return false;
}

function findKing(white) {
  const k = white ? 'K' : 'k';
  for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) if (board[r][c] === k) return [r, c];
  return [-1, -1];
}

function isInCheck(white) {
  const [kr, kc] = findKing(white);
  if (kr === -1) return false;
  const enemy = !white;
  for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) {
    const p = board[r][c];
    if (p !== '.' && isWhite(p) === enemy) {
      if (p === 'P' && kr === r - 1 && Math.abs(kc - c) === 1) return true;
      if (p === 'p' && kr === r + 1 && Math.abs(kc - c) === 1) return true;
      if (p !== 'P' && p !== 'p' && canMove(r, c, kr, kc)) return true;
    }
  }
  return false;
}

function hasLegalMoves(white) {
  for (let fr = 0; fr < 8; fr++) for (let fc = 0; fc < 8; fc++) {
    const p = board[fr][fc];
    if (p === '.' || isWhite(p) !== white) continue;
    for (let tr = 0; tr < 8; tr++) for (let tc = 0; tc < 8; tc++) {
      if (!canMove(fr, fc, tr, tc)) continue;
      const saved = board[tr][tc];
      board[tr][tc] = p; board[fr][fc] = '.';
      const inChk = isInCheck(white);
      board[fr][fc] = p; board[tr][tc] = saved;
      if (!inChk) return true;
    }
  }
  return false;
}

function canCastle(white, kingside) {
  const row = white ? 7 : 0;
  const king = white ? 'K' : 'k';
  const rook = white ? 'R' : 'r';
  if (board[row][4] !== king) return false;
  if (kingside) {
    if (board[row][7] !== rook) return false;
    if (board[row][5] !== '.' || board[row][6] !== '.') return false;
    if (isInCheck(white)) return false;
    const saved = board[row][4];
    board[row][4] = '.'; board[row][5] = king;
    const c1 = isInCheck(white);
    board[row][5] = '.'; board[row][6] = king;
    const c2 = isInCheck(white);
    board[row][6] = '.'; board[row][4] = saved;
    return !c1 && !c2;
  } else {
    if (board[row][0] !== rook) return false;
    if (board[row][1] !== '.' || board[row][2] !== '.' || board[row][3] !== '.') return false;
    if (isInCheck(white)) return false;
    const saved = board[row][4];
    board[row][4] = '.'; board[row][3] = king;
    const c1 = isInCheck(white);
    board[row][3] = '.'; board[row][2] = king;
    const c2 = isInCheck(white);
    board[row][2] = '.'; board[row][4] = saved;
    return !c1 && !c2;
  }
}

function render() {
  const b = document.getElementById('board');
  b.innerHTML = '';
  for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) {
    const sq = document.createElement('div');
    sq.className = 'square ' + ((r + c) % 2 === 0 ? 'light' : 'dark');
    const p = board[r][c];
    if (p !== '.') {
      sq.textContent = p === p.toUpperCase() ? WHITE_PIECES[p] : BLACK_PIECES[p];
      sq.classList.add(p === p.toUpperCase() ? 'white-piece' : 'black-piece');
    }
    if (selected && selected[0] === r && selected[1] === c) sq.classList.add('selected');
    if (legalTargets.some(t => t[0] === r && t[1] === c)) sq.classList.add('legal');
    sq.onclick = () => onSquareClick(r, c);
    b.appendChild(sq);
  }
  const status = document.getElementById('status');
  if (gameOver) return;
  const turn = whiteTurn ? 'Белые' : 'Чёрные';
  const chk = isInCheck(whiteTurn) ? ' — ШАХ!' : '';
  status.textContent = `Ход: ${turn}${chk}`;
}

function onSquareClick(r, c) {
  if (gameOver) return;
  if (selected) {
    if (legalTargets.some(t => t[0] === r && t[1] === c)) {
      makeMove(selected[0], selected[1], r, c);
      selected = null; legalTargets = [];
      render();
      checkGameEnd();
      return;
    }
  }
  const p = board[r][c];
  if (p !== '.' && isWhite(p) === whiteTurn) {
    selected = [r, c];
    legalTargets = [];
    for (let tr = 0; tr < 8; tr++) for (let tc = 0; tc < 8; tc++) {
      if (canMove(r, c, tr, tc)) {
        const saved = board[tr][tc];
        board[tr][tc] = p; board[r][c] = '.';
        if (!isInCheck(whiteTurn)) legalTargets.push([tr, tc]);
        board[r][c] = p; board[tr][tc] = saved;
      }
    }
    // Добавляем рокировку в подсветку
    if (p === 'K' || p === 'k') {
      if (canCastle(whiteTurn, true)) legalTargets.push([r, c + 2]);
      if (canCastle(whiteTurn, false)) legalTargets.push([r, c - 2]);
    }
  } else {
    selected = null; legalTargets = [];
  }
  render();
}
function makeMove(fr, fc, tr, tc) {
  const piece = board[fr][fc];
  if ((piece === 'K' || piece === 'k') && Math.abs(tc - fc) === 2 && tr === fr) {
    const kingside = tc > fc;
    if (canCastle(whiteTurn, kingside)) {
      board[fr][4] = '.'; board[fr][kingside ? 7 : 0] = '.';
      board[fr][kingside ? 6 : 2] = piece;
      board[fr][kingside ? 5 : 3] = whiteTurn ? 'R' : 'r';
      whiteTurn = !whiteTurn;
      return;
    }
  }
  if ((piece === 'P' || piece === 'p') && Math.abs(tc - fc) === 1 && board[tr][tc] === '.' && enPassantTarget && enPassantTarget[0] === tr && enPassantTarget[1] === tc) {
    board[fr][tc] = '.';
  }
  board[tr][tc] = piece;
  board[fr][fc] = '.';
  if (piece === 'P' && tr === 0) board[tr][tc] = 'Q';
  if (piece === 'p' && tr === 7) board[tr][tc] = 'q';
  enPassantTarget = (Math.abs(tr - fr) === 2 && (piece === 'P' || piece === 'p')) ? [(fr + tr) / 2, fc] : null;
  whiteTurn = !whiteTurn;
}

function checkGameEnd() {
  if (!hasLegalMoves(whiteTurn)) {
    gameOver = true;
    const status = document.getElementById('status');
    if (isInCheck(whiteTurn)) {
      status.textContent = `МАТ! Победа ${whiteTurn ? 'чёрных' : 'белых'} 🏆`;
    } else {
      status.textContent = 'ПАТ! Ничья 🤝';
    }
  }
}

function restart() {
  board = [
    ['r','n','b','q','k','b','n','r'],
    ['p','p','p','p','p','p','p','p'],
    ['.','.','.','.','.','.','.','.'],
    ['.','.','.','.','.','.','.','.'],
    ['.','.','.','.','.','.','.','.'],
    ['.','.','.','.','.','.','.','.'],
    ['P','P','P','P','P','P','P','P'],
    ['R','N','B','Q','K','B','N','R'],
  ];
  whiteTurn = true;
  selected = null; legalTargets = []; enPassantTarget = null;
  gameOver = false;
  render();
}

render();
</script>
</body>
</html>
