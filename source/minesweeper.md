# Minesweeper

A classic Minesweeper game implementation that runs directly in your browser. Left-click to reveal cells, right-click to flag potential mines. The first click is always safe!

```{raw} html
<div id="minesweeper-container">
  <style>
    #minesweeper-container {
      max-width: 720px;
      margin: 2rem auto;
      padding: 1rem;
    }
    
    .ms-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1.5rem;
      padding: 1rem;
      background: var(--pst-color-background-secondary, rgba(128, 128, 128, 0.1));
      border-radius: 0.5rem;
    }
    
    .ms-control-group {
      display: flex;
      gap: 0.5rem;
      align-items: center;
    }
    
    .ms-select {
      padding: 0.375rem 0.75rem;
      border: 1px solid var(--pst-color-border, rgba(128, 128, 128, 0.3));
      border-radius: 0.25rem;
      background: var(--pst-color-background, white);
      color: var(--pst-color-text-base, currentColor);
      font-size: 0.875rem;
      cursor: pointer;
    }
    
    .ms-button {
      padding: 0.375rem 0.75rem;
      border: 1px solid var(--pst-color-border, rgba(128, 128, 128, 0.3));
      border-radius: 0.25rem;
      background: var(--pst-color-background, white);
      color: var(--pst-color-text-base, currentColor);
      font-size: 0.875rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    
    .ms-button:hover {
      background: var(--pst-color-background-secondary, rgba(128, 128, 128, 0.1));
    }
    
    .ms-info {
      font-family: monospace;
      font-size: 0.875rem;
      padding: 0.25rem 0.5rem;
      background: var(--pst-color-background, white);
      border: 1px solid var(--pst-color-border, rgba(128, 128, 128, 0.2));
      border-radius: 0.25rem;
      min-width: 3.5rem;
      text-align: center;
    }
    
    .ms-board-wrapper {
      display: flex;
      justify-content: center;
      overflow-x: auto;
    }
    
    .ms-board {
      display: inline-grid;
      gap: 1px;
      padding: 1rem;
      background: var(--pst-color-border, rgba(128, 128, 128, 0.2));
      border-radius: 0.5rem;
      user-select: none;
      -webkit-user-select: none;
    }
    
    .ms-cell {
      width: 32px;
      height: 32px;
      background: var(--pst-color-background, white);
      border: 1px solid var(--pst-color-border, rgba(128, 128, 128, 0.3));
      border-radius: 0.125rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      font-weight: 600;
      transition: all 0.1s ease;
      position: relative;
    }
    
    .ms-cell:hover:not(.ms-revealed):not(.ms-game-over) {
      background: var(--pst-color-background-secondary, rgba(128, 128, 128, 0.05));
      transform: translateY(-1px);
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    }
    
    .ms-cell:focus {
      outline: 2px solid var(--pst-color-link, #0969da);
      outline-offset: -1px;
    }
    
    .ms-cell.ms-revealed {
      background: var(--pst-color-background-secondary, rgba(128, 128, 128, 0.05));
      border-color: transparent;
      cursor: default;
    }
    
    .ms-cell.ms-mine {
      background: rgba(255, 0, 0, 0.15);
    }
    
    .ms-cell.ms-flagged::before {
      content: '🚩';
      position: absolute;
      font-size: 18px;
    }
    
    .ms-cell.ms-mine.ms-revealed::before {
      content: '💣';
      position: absolute;
      font-size: 18px;
    }
    
    /* Number colors with good contrast */
    .ms-cell[data-count="1"] { color: #0969da; }
    .ms-cell[data-count="2"] { color: #2e7d32; }
    .ms-cell[data-count="3"] { color: #d32f2f; }
    .ms-cell[data-count="4"] { color: #7b1fa2; }
    .ms-cell[data-count="5"] { color: #ff6f00; }
    .ms-cell[data-count="6"] { color: #00897b; }
    .ms-cell[data-count="7"] { color: #424242; }
    .ms-cell[data-count="8"] { color: #880e4f; }
    
    .ms-message {
      text-align: center;
      padding: 1rem;
      margin-top: 1rem;
      background: var(--pst-color-background-secondary, rgba(128, 128, 128, 0.1));
      border-radius: 0.5rem;
      font-weight: 500;
    }
    
    .ms-message.ms-win {
      background: rgba(76, 175, 80, 0.1);
      color: #2e7d32;
    }
    
    .ms-message.ms-lose {
      background: rgba(244, 67, 54, 0.1);
      color: #d32f2f;
    }
    
    @media (max-width: 640px) {
      .ms-cell {
        width: 28px;
        height: 28px;
        font-size: 12px;
      }
      
      .ms-controls {
        flex-direction: column;
        align-items: stretch;
      }
      
      .ms-control-group {
        justify-content: center;
      }
    }
    
    @media (max-width: 480px) {
      .ms-cell {
        width: 24px;
        height: 24px;
      }
      
      .ms-cell.ms-flagged::before,
      .ms-cell.ms-mine.ms-revealed::before {
        font-size: 14px;
      }
    }
  </style>
  
  <div class="ms-controls">
    <div class="ms-control-group">
      <label for="ms-difficulty">Difficulty:</label>
      <select id="ms-difficulty" class="ms-select">
        <option value="beginner">Beginner (9×9, 10 mines)</option>
        <option value="intermediate">Intermediate (16×16, 40 mines)</option>
        <option value="expert">Expert (16×30, 99 mines)</option>
      </select>
    </div>
    <div class="ms-control-group">
      <button id="ms-restart" class="ms-button">New Game</button>
    </div>
    <div class="ms-control-group">
      <span>Mines:</span>
      <span id="ms-mines" class="ms-info">10</span>
      <span>Time:</span>
      <span id="ms-timer" class="ms-info">0</span>
    </div>
  </div>
  
  <div class="ms-board-wrapper">
    <div id="ms-board" class="ms-board"></div>
  </div>
  
  <div id="ms-message" class="ms-message" style="display: none;"></div>
  
  <script>
    (function() {
      'use strict';
      
      // Game configuration
      const configs = {
        beginner: { rows: 9, cols: 9, mines: 10 },
        intermediate: { rows: 16, cols: 16, mines: 40 },
        expert: { rows: 16, cols: 30, mines: 99 }
      };
      
      // Game state
      let gameState = {
        board: [],
        revealed: [],
        flagged: [],
        firstClick: true,
        gameOver: false,
        gameWon: false,
        mineCount: 0,
        flagCount: 0,
        timer: 0,
        timerInterval: null,
        currentConfig: null
      };
      
      // DOM elements
      const boardEl = document.getElementById('ms-board');
      const difficultyEl = document.getElementById('ms-difficulty');
      const restartBtn = document.getElementById('ms-restart');
      const minesEl = document.getElementById('ms-mines');
      const timerEl = document.getElementById('ms-timer');
      const messageEl = document.getElementById('ms-message');
      
      /**
       * Initialize a new game
       */
      function initGame(difficulty = 'beginner') {
        // Clear timer
        if (gameState.timerInterval) {
          clearInterval(gameState.timerInterval);
        }
        
        // Reset state
        gameState = {
          ...gameState,
          board: [],
          revealed: [],
          flagged: [],
          firstClick: true,
          gameOver: false,
          gameWon: false,
          timer: 0,
          timerInterval: null,
          currentConfig: configs[difficulty]
        };
        
        const { rows, cols, mines } = gameState.currentConfig;
        gameState.mineCount = mines;
        gameState.flagCount = 0;
        
        // Initialize empty board
        for (let r = 0; r < rows; r++) {
          gameState.board[r] = [];
          gameState.revealed[r] = [];
          gameState.flagged[r] = [];
          for (let c = 0; c < cols; c++) {
            gameState.board[r][c] = 0;
            gameState.revealed[r][c] = false;
            gameState.flagged[r][c] = false;
          }
        }
        
        // Update UI
        minesEl.textContent = mines;
        timerEl.textContent = '0';
        messageEl.style.display = 'none';
        
        renderBoard();
      }
      
      /**
       * Generate mines after first click (avoiding clicked position)
       */
      function generateMines(avoidRow, avoidCol) {
        const { rows, cols, mines } = gameState.currentConfig;
        let placedMines = 0;
        
        // Create safe zone around first click
        const safeZone = new Set();
        for (let dr = -1; dr <= 1; dr++) {
          for (let dc = -1; dc <= 1; dc++) {
            const r = avoidRow + dr;
            const c = avoidCol + dc;
            if (r >= 0 && r < rows && c >= 0 && c < cols) {
              safeZone.add(`${r},${c}`);
            }
          }
        }
        
        while (placedMines < mines) {
          const r = Math.floor(Math.random() * rows);
          const c = Math.floor(Math.random() * cols);
          
          if (!safeZone.has(`${r},${c}`) && gameState.board[r][c] !== -1) {
            gameState.board[r][c] = -1; // -1 represents a mine
            placedMines++;
            
            // Update adjacent cell counts
            for (let dr = -1; dr <= 1; dr++) {
              for (let dc = -1; dc <= 1; dc++) {
                const nr = r + dr;
                const nc = c + dc;
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && gameState.board[nr][nc] !== -1) {
                  gameState.board[nr][nc]++;
                }
              }
            }
          }
        }
      }
      
      /**
       * Render the game board
       */
      function renderBoard() {
        const { rows, cols } = gameState.currentConfig;
        
        boardEl.innerHTML = '';
        boardEl.style.gridTemplateColumns = `repeat(${cols}, 1fr)`;
        
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            const cell = document.createElement('div');
            cell.className = 'ms-cell';
            cell.tabIndex = 0;
            cell.dataset.row = r;
            cell.dataset.col = c;
            
            // Prevent context menu
            cell.addEventListener('contextmenu', (e) => {
              e.preventDefault();
              if (!gameState.gameOver) {
                toggleFlag(r, c);
              }
            });
            
            // Click handlers
            cell.addEventListener('click', () => {
              if (!gameState.gameOver) {
                handleCellClick(r, c);
              }
            });
            
            // Keyboard handlers
            cell.addEventListener('keydown', (e) => {
              if (gameState.gameOver) return;
              
              if (e.key === ' ' || e.key === 'Enter') {
                e.preventDefault();
                handleCellClick(r, c);
              } else if (e.key === 'f' || e.key === 'F') {
                e.preventDefault();
                toggleFlag(r, c);
              }
            });
            
            // Touch support for flagging
            let touchTimeout;
            cell.addEventListener('touchstart', (e) => {
              touchTimeout = setTimeout(() => {
                e.preventDefault();
                if (!gameState.gameOver) {
                  toggleFlag(r, c);
                }
              }, 500);
            });
            
            cell.addEventListener('touchend', () => {
              clearTimeout(touchTimeout);
            });
            
            boardEl.appendChild(cell);
          }
        }
        
        updateBoard();
      }
      
      /**
       * Update board display based on game state
       */
      function updateBoard() {
        const { rows, cols } = gameState.currentConfig;
        
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            const cell = boardEl.children[r * cols + c];
            
            cell.className = 'ms-cell';
            cell.textContent = '';
            delete cell.dataset.count;
            
            if (gameState.flagged[r][c]) {
              cell.classList.add('ms-flagged');
            } else if (gameState.revealed[r][c]) {
              cell.classList.add('ms-revealed');
              
              if (gameState.board[r][c] === -1) {
                cell.classList.add('ms-mine');
              } else if (gameState.board[r][c] > 0) {
                cell.textContent = gameState.board[r][c];
                cell.dataset.count = gameState.board[r][c];
              }
            }
            
            if (gameState.gameOver) {
              cell.classList.add('ms-game-over');
            }
          }
        }
        
        // Update mine counter
        minesEl.textContent = Math.max(0, gameState.mineCount - gameState.flagCount);
      }
      
      /**
       * Handle cell click
       */
      function handleCellClick(row, col) {
        if (gameState.flagged[row][col] || gameState.revealed[row][col]) {
          return;
        }
        
        // First click setup
        if (gameState.firstClick) {
          gameState.firstClick = false;
          generateMines(row, col);
          startTimer();
        }
        
        revealCell(row, col);
        
        if (gameState.board[row][col] === -1) {
          gameOver(false);
        } else {
          checkWin();
        }
      }
      
      /**
       * Reveal a cell (with flood fill for empty cells)
       */
      function revealCell(row, col) {
        const { rows, cols } = gameState.currentConfig;
        
        if (row < 0 || row >= rows || col < 0 || col >= cols) {
          return;
        }
        
        if (gameState.revealed[row][col] || gameState.flagged[row][col]) {
          return;
        }
        
        gameState.revealed[row][col] = true;
        
        // Flood fill for empty cells
        if (gameState.board[row][col] === 0) {
          for (let dr = -1; dr <= 1; dr++) {
            for (let dc = -1; dc <= 1; dc++) {
              revealCell(row + dr, col + dc);
            }
          }
        }
        
        updateBoard();
      }
      
      /**
       * Toggle flag on a cell
       */
      function toggleFlag(row, col) {
        if (gameState.revealed[row][col]) {
          return;
        }
        
        gameState.flagged[row][col] = !gameState.flagged[row][col];
        gameState.flagCount += gameState.flagged[row][col] ? 1 : -1;
        
        updateBoard();
      }
      
      /**
       * Check for win condition
       */
      function checkWin() {
        const { rows, cols } = gameState.currentConfig;
        let revealedCount = 0;
        let totalCells = rows * cols;
        
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            if (gameState.revealed[r][c]) {
              revealedCount++;
            }
          }
        }
        
        if (revealedCount === totalCells - gameState.mineCount) {
          gameOver(true);
        }
      }
      
      /**
       * End the game
       */
      function gameOver(won) {
        gameState.gameOver = true;
        gameState.gameWon = won;
        
        // Stop timer
        if (gameState.timerInterval) {
          clearInterval(gameState.timerInterval);
        }
        
        // Reveal all mines if lost
        if (!won) {
          const { rows, cols } = gameState.currentConfig;
          for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
              if (gameState.board[r][c] === -1) {
                gameState.revealed[r][c] = true;
              }
            }
          }
        }
        
        // Show message
        messageEl.textContent = won ? '🎉 You Won! Well done!' : '💥 Game Over! Try again?';
        messageEl.className = 'ms-message ' + (won ? 'ms-win' : 'ms-lose');
        messageEl.style.display = 'block';
        
        updateBoard();
      }
      
      /**
       * Start the timer
       */
      function startTimer() {
        gameState.timerInterval = setInterval(() => {
          gameState.timer++;
          timerEl.textContent = gameState.timer;
        }, 1000);
      }
      
      // Event listeners
      difficultyEl.addEventListener('change', (e) => {
        initGame(e.target.value);
      });
      
      restartBtn.addEventListener('click', () => {
        initGame(difficultyEl.value);
      });
      
      // Keyboard shortcut for restart
      document.addEventListener('keydown', (e) => {
        if (e.key === 'r' || e.key === 'R') {
          initGame(difficultyEl.value);
        }
      });
      
      // Initialize the game
      initGame('beginner');
    })();
  </script>
</div>
```

## How to Play

- **Left Click**: Reveal a cell
- **Right Click**: Place/remove a flag
- **Touch & Hold**: Flag on mobile devices
- **Keyboard**: Use arrow keys to navigate, Space/Enter to reveal, F to flag, R to restart

## Game Rules

1. The goal is to reveal all cells that don't contain mines
2. Numbers indicate how many mines are adjacent to that cell
3. Use flags to mark suspected mine locations
4. Your first click is always safe - no mine will be placed there
5. The game ends when you reveal a mine (lose) or all safe cells (win)

## Difficulty Levels

- **Beginner**: 9×9 grid with 10 mines
- **Intermediate**: 16×16 grid with 40 mines  
- **Expert**: 16×30 grid with 99 mines

---

*This game is built with vanilla JavaScript and runs entirely in your browser. No external dependencies required.*