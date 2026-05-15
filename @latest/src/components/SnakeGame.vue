<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Game constants
const GRID_SIZE = 30
const CELL_SIZE = 10
const INITIAL_SPEED = 100
const SPEED_INCREMENT = 10
const MIN_SPEED = 5

// Types
type Position = { x: number; y: number }
type Direction = 'UP' | 'DOWN' | 'LEFT' | 'RIGHT'

// Pre-computed grid indices to avoid template type issues
const gridIndices = computed(() => Array.from({ length: GRID_SIZE }, (_, i) => i))

// Reactive state
const snake = ref<Position[]>([{ x: 10, y: 10 }])
const food = ref<Position>({ x: 15, y: 15 })
const direction = ref<Direction>('RIGHT')
const nextDirection = ref<Direction>('RIGHT')
const score = ref(0)
const highScore = ref(parseInt(localStorage.getItem('snakeHighScore') || '0'))
const gameOver = ref(false)
const isPaused = ref(false)
const speed = ref(INITIAL_SPEED)

let gameLoop: ReturnType<typeof setInterval> | null = null

// Generate random food position not on snake
function generateFood(): Position {
  let newFood: Position
  do {
    newFood = {
      x: Math.floor(Math.random() * GRID_SIZE),
      y: Math.floor(Math.random() * GRID_SIZE)
    }
  } while (snake.value.some(segment => segment.x === newFood.x && segment.y === newFood.y))
  return newFood
}

// Check if position is on snake
function isSnakeAt(x: number, y: number): boolean {
  return snake.value.some(segment => segment.x === x && segment.y === y)
}

// Check if position is snake head
function isSnakeHead(x: number, y: number): boolean {
  const head = snake.value[0]
  return head !== undefined && head.x === x && head.y === y
}

// Check if position is food
function isFoodAt(x: number, y: number): boolean {
  return food.value.x === x && food.value.y === y
}

// Move snake
function moveSnake() {
  if (gameOver.value || isPaused.value) return

  direction.value = nextDirection.value

  const currentHead = snake.value[0]
  if (!currentHead) return
  const head: Position = { x: currentHead.x, y: currentHead.y }

  switch (direction.value) {
    case 'UP':
      head.y -= 1
      break
    case 'DOWN':
      head.y += 1
      break
    case 'LEFT':
      head.x -= 1
      break
    case 'RIGHT':
      head.x += 1
      break
  }

  // Wall collision
  if (head.x < 0 || head.x >= GRID_SIZE || head.y < 0 || head.y >= GRID_SIZE) {
    endGame()
    return
  }

  // Self collision
  if (snake.value.some(segment => segment.x === head.x && segment.y === head.y)) {
    endGame()
    return
  }

  snake.value.unshift(head)

  // Check food collision
  if (head.x === food.value.x && head.y === food.value.y) {
    score.value += 10
    if (score.value > highScore.value) {
      highScore.value = score.value
      localStorage.setItem('snakeHighScore', highScore.value.toString())
    }
    food.value = generateFood()
    // Increase speed
    if (speed.value > MIN_SPEED) {
      speed.value -= SPEED_INCREMENT
      restartGameLoop()
    }
  } else {
    snake.value.pop()
  }
}

// End game
function endGame() {
  gameOver.value = true
  if (gameLoop) {
    clearInterval(gameLoop)
    gameLoop = null
  }
}

// Restart game loop with new speed
function restartGameLoop() {
  if (gameLoop) {
    clearInterval(gameLoop)
  }
  gameLoop = setInterval(moveSnake, speed.value)
}

// Start game
function startGame() {
  snake.value = [{ x: 10, y: 10 }]
  food.value = generateFood()
  direction.value = 'RIGHT'
  nextDirection.value = 'RIGHT'
  score.value = 0
  gameOver.value = false
  isPaused.value = false
  speed.value = INITIAL_SPEED
  restartGameLoop()
}

// Toggle pause
function togglePause() {
  if (gameOver.value) return
  isPaused.value = !isPaused.value
}

// Handle keyboard input
function handleKeydown(event: KeyboardEvent) {
  const key = event.key

  // Prevent default scrolling for arrow keys
  if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(key)) {
    event.preventDefault()
  }

  // Restart game
  if (key === 'Enter' && gameOver.value) {
    startGame()
    return
  }

  // Pause
  if (key === ' ' || key === 'p' || key === 'P') {
    togglePause()
    return
  }

  // Direction controls
  if (gameOver.value || isPaused.value) return

  switch (key) {
    case 'ArrowUp':
    case 'w':
    case 'W':
      if (direction.value !== 'DOWN') nextDirection.value = 'UP'
      break
    case 'ArrowDown':
    case 's':
    case 'S':
      if (direction.value !== 'UP') nextDirection.value = 'DOWN'
      break
    case 'ArrowLeft':
    case 'a':
    case 'A':
      if (direction.value !== 'RIGHT') nextDirection.value = 'LEFT'
      break
    case 'ArrowRight':
    case 'd':
    case 'D':
      if (direction.value !== 'LEFT') nextDirection.value = 'RIGHT'
      break
  }
}

// Lifecycle hooks
onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  startGame()
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  if (gameLoop) {
    clearInterval(gameLoop)
  }
})
</script>

<template>
  <div class="snake-game">
    <h1 class="title">🐍 Snake Game</h1>

    <div class="stats">
      <div class="stat">
        <span class="stat-label">Score:</span>
        <span class="stat-value">{{ score }}</span>
      </div>
      <div class="stat">
        <span class="stat-label">High Score:</span>
        <span class="stat-value">{{ highScore }}</span>
      </div>
      <div class="stat">
        <span class="stat-label">Speed:</span>
        <span class="stat-value">{{ Math.round((INITIAL_SPEED - speed) / SPEED_INCREMENT) + 1 }}</span>
      </div>
    </div>

    <div class="game-board-wrapper">
      <div
        class="game-board"
        :style="{
          gridTemplateColumns: `repeat(${GRID_SIZE}, ${CELL_SIZE}px)`,
          gridTemplateRows: `repeat(${GRID_SIZE}, ${CELL_SIZE}px)`
        }"
      >
        <div
          v-for="y in gridIndices"
          :key="`row-${y}`"
          class="row"
        >
          <div
            v-for="x in gridIndices"
            :key="`cell-${x}-${y}`"
            class="cell"
            :class="{
              'snake-head': isSnakeHead(x, y),
              'snake-body': isSnakeAt(x, y) && !isSnakeHead(x, y),
              'food': isFoodAt(x, y)
            }"
          />
        </div>
      </div>

      <!-- Game Over Overlay -->
      <div v-if="gameOver" class="overlay">
        <div class="overlay-content">
          <h2>Game Over!</h2>
          <p class="final-score">Final Score: {{ score }}</p>
          <button class="btn btn-primary" @click="startGame">
            Play Again (Enter)
          </button>
        </div>
      </div>

      <!-- Pause Overlay -->
      <div v-if="isPaused && !gameOver" class="overlay">
        <div class="overlay-content">
          <h2>Paused</h2>
          <p>Press Space or P to resume</p>
        </div>
      </div>
    </div>

    <div class="controls">
      <button class="btn btn-primary" @click="startGame">
        New Game
      </button>
      <button class="btn btn-secondary" @click="togglePause" :disabled="gameOver">
        {{ isPaused ? 'Resume' : 'Pause' }}
      </button>
    </div>

    <div class="instructions">
      <h3>How to Play</h3>
      <div class="instruction-grid">
        <div class="instruction-item">
          <span class="key">↑ ↓ ← →</span>
          <span>Arrow keys to move</span>
        </div>
        <div class="instruction-item">
          <span class="key">W A S D</span>
          <span>Alternative controls</span>
        </div>
        <div class="instruction-item">
          <span class="key">Space / P</span>
          <span>Pause game</span>
        </div>
        <div class="instruction-item">
          <span class="key">Enter</span>
          <span>Restart after game over</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.snake-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  color: #eee;
}

.title {
  font-size: 2.5rem;
  margin-bottom: 10px;
  color: #4ecca3;
  text-shadow: 0 0 10px rgba(78, 204, 163, 0.5);
}

.stats {
  display: flex;
  gap: 30px;
  margin-bottom: 20px;
  background: rgba(255, 255, 255, 0.05);
  padding: 12px 24px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.stat {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-label {
  font-size: 0.85rem;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #4ecca3;
}

.game-board-wrapper {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 0 30px rgba(0, 0, 0, 0.5);
}

.game-board {
  display: grid;
  background: #0f0f23;
  border: 2px solid #4ecca3;
  border-radius: 12px;
  padding: 4px;
  gap: 1px;
}

.row {
  display: contents;
}

.cell {
  width: v-bind(CELL_SIZE + 'px');
  height: v-bind(CELL_SIZE + 'px');
  background: #1a1a2e;
  border-radius: 2px;
  transition: background-color 0.1s;
}

.cell.snake-head {
  background: #4ecca3;
  border-radius: 4px;
  box-shadow: 0 0 8px rgba(78, 204, 163, 0.6);
}

.cell.snake-body {
  background: #2d8a6e;
  border-radius: 3px;
}

.cell.food {
  background: #ff6b6b;
  border-radius: 50%;
  box-shadow: 0 0 10px rgba(255, 107, 107, 0.6);
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(0.85);
  }
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.overlay-content {
  text-align: center;
  padding: 30px;
}

.overlay-content h2 {
  font-size: 2rem;
  margin-bottom: 10px;
  color: #ff6b6b;
}

.final-score {
  font-size: 1.3rem;
  margin-bottom: 20px;
  color: #4ecca3;
}

.controls {
  display: flex;
  gap: 15px;
  margin-top: 20px;
}

.btn {
  padding: 12px 24px;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.btn:active:not(:disabled) {
  transform: translateY(0);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #4ecca3;
  color: #1a1a2e;
}

.btn-primary:hover:not(:disabled) {
  background: #3db892;
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.1);
  color: #eee;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.btn-secondary:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.2);
}

.instructions {
  margin-top: 25px;
  text-align: center;
}

.instructions h3 {
  margin-bottom: 15px;
  color: #888;
  font-size: 1rem;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.instruction-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px 30px;
}

.instruction-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9rem;
  color: #aaa;
}

.key {
  background: rgba(255, 255, 255, 0.1);
  padding: 4px 10px;
  border-radius: 6px;
  font-family: monospace;
  font-size: 0.85rem;
  color: #4ecca3;
  border: 1px solid rgba(255, 255, 255, 0.15);
  white-space: nowrap;
}

@media (max-width: 600px) {
  .title {
    font-size: 1.8rem;
  }

  .stats {
    gap: 15px;
    padding: 10px 16px;
  }

  .stat-value {
    font-size: 1.2rem;
  }

  .instruction-grid {
    grid-template-columns: 1fr;
  }
}
</style>

