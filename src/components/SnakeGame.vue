<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const DIRECTION = {
  UP: { x: 0, y: -1 },
  DOWN: { x: 0, y: 1 },
  LEFT: { x: -1, y: 0 },
  RIGHT: { x: 1, y: 0 }
}

const DIFFICULTY = {
  EASY: {
    name: '简单',
    speed: 350,
    hasObstacles: false,
    description: '适合新手，速度较慢'
  },
  MEDIUM: {
    name: '中等',
    speed: 200,
    hasObstacles: false,
    description: '速度较快，适合有经验玩家'
  },
  HARD: {
    name: '困难',
    speed: 120,
    hasObstacles: true,
    description: '速度快，且有随机障碍物'
  }
}

const GRID_SIZE = 20
const INITIAL_SPEED = 250
const SPEED_INCREMENT = 2

const gameState = ref('idle')
const snake = ref([])
const food = ref({ x: 0, y: 0 })
const direction = ref(DIRECTION.RIGHT)
const nextDirection = ref(DIRECTION.RIGHT)
const score = ref(0)
const highScore = ref(0)
const touchStart = ref({ x: 0, y: 0 })
const gameLoopRef = ref(null)
const gridSize = ref(GRID_SIZE)
const currentDifficulty = ref('EASY')
const obstacle = ref(null)
const obstacleTimer = ref(null)

const cellSize = computed(() => {
  const maxWidth = Math.min(window.innerWidth - 40, 400)
  const maxHeight = Math.min(window.innerHeight - 200, 400)
  const size = Math.min(maxWidth, maxHeight)
  return Math.floor(size / gridSize.value)
})

const canvasSize = computed(() => {
  return cellSize.value * gridSize.value
})

const difficultySpeed = computed(() => {
  return DIFFICULTY[currentDifficulty.value].speed
})

const hasObstacles = computed(() => {
  return DIFFICULTY[currentDifficulty.value].hasObstacles
})

const loadHighScore = () => {
  const saved = localStorage.getItem('snakeHighScore')
  if (saved) {
    highScore.value = parseInt(saved, 10)
  }
}

const saveHighScore = () => {
  localStorage.setItem('snakeHighScore', highScore.value.toString())
}

const initGame = () => {
  snake.value = [
    { x: 10, y: 10 },
    { x: 9, y: 10 },
    { x: 8, y: 10 }
  ]
  direction.value = DIRECTION.RIGHT
  nextDirection.value = DIRECTION.RIGHT
  score.value = 0
  obstacle.value = null
  if (obstacleTimer.value) {
    clearTimeout(obstacleTimer.value)
    obstacleTimer.value = null
  }
  generateFood()
}

const generateFood = () => {
  let newFood
  do {
    newFood = {
      x: Math.floor(Math.random() * gridSize.value),
      y: Math.floor(Math.random() * gridSize.value)
    }
  } while (
    snake.value.some(segment => segment.x === newFood.x && segment.y === newFood.y) ||
    (obstacle.value && obstacle.value.x === newFood.x && obstacle.value.y === newFood.y)
  )
  food.value = newFood
}

const generateObstacle = () => {
  if (!hasObstacles.value) return
  
  let newObstacle
  let attempts = 0
  do {
    newObstacle = {
      x: Math.floor(Math.random() * gridSize.value),
      y: Math.floor(Math.random() * gridSize.value)
    }
    attempts++
  } while (
    attempts < 100 &&
    (
      snake.value.some(segment => segment.x === newObstacle.x && segment.y === newObstacle.y) ||
      (food.value && food.value.x === newObstacle.x && food.value.y === newObstacle.y) ||
      (obstacle.value && obstacle.value.x === newObstacle.x && obstacle.value.y === newObstacle.y)
    )
  )
  
  if (attempts < 100) {
    obstacle.value = newObstacle
    
    const obstacleDuration = 8000 + Math.random() * 4000
    obstacleTimer.value = setTimeout(() => {
      obstacle.value = null
      setTimeout(generateObstacle, 1000 + Math.random() * 2000)
    }, obstacleDuration)
  }
}

const moveSnake = () => {
  if (gameState.value !== 'playing') return

  direction.value = nextDirection.value

  const head = snake.value[0]
  const newHead = {
    x: head.x + direction.value.x,
    y: head.y + direction.value.y
  }

  if (checkCollision(newHead)) {
    endGame()
    return
  }

  snake.value.unshift(newHead)

  if (newHead.x === food.value.x && newHead.y === food.value.y) {
    score.value += 10
    if (score.value > highScore.value) {
      highScore.value = score.value
      saveHighScore()
    }
    generateFood()
  } else {
    snake.value.pop()
  }
}

const checkCollision = (head) => {
  if (head.x < 0 || head.x >= gridSize.value || head.y < 0 || head.y >= gridSize.value) {
    return true
  }

  if (snake.value.some(segment => segment.x === head.x && segment.y === head.y)) {
    return true
  }

  if (obstacle.value && obstacle.value.x === head.x && obstacle.value.y === head.y) {
    return true
  }

  return false
}

const startGame = () => {
  if (gameState.value === 'playing') return
  initGame()
  gameState.value = 'playing'
  if (gameLoopRef.value) clearInterval(gameLoopRef.value)
  gameLoopRef.value = setInterval(moveSnake, difficultySpeed.value)
  
  if (hasObstacles.value) {
    setTimeout(generateObstacle, 3000)
  }
}

const pauseGame = () => {
  if (gameState.value === 'playing') {
    gameState.value = 'paused'
    if (gameLoopRef.value) clearInterval(gameLoopRef.value)
  } else if (gameState.value === 'paused') {
    gameState.value = 'playing'
    gameLoopRef.value = setInterval(moveSnake, difficultySpeed.value)
  }
}

const endGame = () => {
  gameState.value = 'gameover'
  if (gameLoopRef.value) clearInterval(gameLoopRef.value)
  if (obstacleTimer.value) {
    clearTimeout(obstacleTimer.value)
    obstacleTimer.value = null
  }
}

const restartGame = () => {
  if (gameLoopRef.value) clearInterval(gameLoopRef.value)
  if (obstacleTimer.value) {
    clearTimeout(obstacleTimer.value)
    obstacleTimer.value = null
  }
  initGame()
  gameState.value = 'playing'
  gameLoopRef.value = setInterval(moveSnake, difficultySpeed.value)
  
  if (hasObstacles.value) {
    setTimeout(generateObstacle, 3000)
  }
}

const changeDifficulty = (difficulty) => {
  if (gameState.value === 'playing' || gameState.value === 'paused') return
  currentDifficulty.value = difficulty
}

const changeDirection = (newDir) => {
  const currentDir = nextDirection.value
  if (
    (newDir === DIRECTION.UP && currentDir === DIRECTION.DOWN) ||
    (newDir === DIRECTION.DOWN && currentDir === DIRECTION.UP) ||
    (newDir === DIRECTION.LEFT && currentDir === DIRECTION.RIGHT) ||
    (newDir === DIRECTION.RIGHT && currentDir === DIRECTION.LEFT)
  ) {
    return
  }
  nextDirection.value = newDir
}

const handleKeyDown = (event) => {
  if (gameState.value !== 'playing') return

  switch (event.key) {
    case 'ArrowUp':
    case 'w':
    case 'W':
      event.preventDefault()
      changeDirection(DIRECTION.UP)
      break
    case 'ArrowDown':
    case 's':
    case 'S':
      event.preventDefault()
      changeDirection(DIRECTION.DOWN)
      break
    case 'ArrowLeft':
    case 'a':
    case 'A':
      event.preventDefault()
      changeDirection(DIRECTION.LEFT)
      break
    case 'ArrowRight':
    case 'd':
    case 'D':
      event.preventDefault()
      changeDirection(DIRECTION.RIGHT)
      break
    case ' ':
    case 'Escape':
      event.preventDefault()
      pauseGame()
      break
  }
}

const handleTouchStart = (event) => {
  const touch = event.touches[0]
  touchStart.value = { x: touch.clientX, y: touch.clientY }
}

const handleTouchEnd = (event) => {
  if (gameState.value !== 'playing') return

  const touch = event.changedTouches[0]
  const touchEnd = { x: touch.clientX, y: touch.clientY }
  const deltaX = touchEnd.x - touchStart.value.x
  const deltaY = touchEnd.y - touchStart.value.y
  const minSwipeDistance = 30

  if (Math.abs(deltaX) > Math.abs(deltaY)) {
    if (Math.abs(deltaX) > minSwipeDistance) {
      changeDirection(deltaX > 0 ? DIRECTION.RIGHT : DIRECTION.LEFT)
    }
  } else {
    if (Math.abs(deltaY) > minSwipeDistance) {
      changeDirection(deltaY > 0 ? DIRECTION.DOWN : DIRECTION.UP)
    }
  }
}

const handleResize = () => {
  cellSize.value
}

onMounted(() => {
  loadHighScore()
  initGame()
  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  if (gameLoopRef.value) clearInterval(gameLoopRef.value)
  if (obstacleTimer.value) clearTimeout(obstacleTimer.value)
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('resize', handleResize)
})

watch(gameState, (newState) => {
  if (newState === 'idle' || newState === 'gameover') {
    if (gameLoopRef.value) {
      clearInterval(gameLoopRef.value)
      gameLoopRef.value = null
    }
    if (obstacleTimer.value) {
      clearTimeout(obstacleTimer.value)
      obstacleTimer.value = null
    }
  }
})

watch(currentDifficulty, () => {
  if (gameState.value === 'idle') {
    initGame()
  }
})
</script>

<template>
  <div class="snake-game">
    <div class="game-header">
      <div class="score-display">
        <div class="score-item">
          <span class="score-label">分数</span>
          <span class="score-value">{{ score }}</span>
        </div>
        <div class="score-item">
          <span class="score-label">最高分</span>
          <span class="score-value high-score">{{ highScore }}</span>
        </div>
      </div>
      <div class="game-title">贪吃蛇</div>
    </div>

    <div class="difficulty-selector" v-if="gameState === 'idle' || gameState === 'gameover'">
      <div class="difficulty-label">选择难度：</div>
      <div class="difficulty-buttons">
        <button 
          v-for="(config, key) in DIFFICULTY" 
          :key="key"
          @click="changeDifficulty(key)"
          class="difficulty-button"
          :class="{ active: currentDifficulty === key }"
        >
          {{ config.name }}
        </button>
      </div>
      <div class="difficulty-description">
        {{ DIFFICULTY[currentDifficulty].description }}
      </div>
    </div>

    <div class="game-container" :style="{ width: canvasSize + 'px', height: canvasSize + 'px' }">
      <div 
        class="game-canvas" 
        :style="{ width: canvasSize + 'px', height: canvasSize + 'px' }"
        @touchstart.prevent="handleTouchStart"
        @touchend.prevent="handleTouchEnd"
      >
        <div 
          v-for="(segment, index) in snake" 
          :key="index"
          class="snake-segment"
          :class="{ 'snake-head': index === 0 }"
          :style="{
            width: cellSize * 0.75 + 'px',
            height: cellSize * 0.75 + 'px',
            left: segment.x * cellSize + cellSize * 0.125 + 'px',
            top: segment.y * cellSize + cellSize * 0.125 + 'px',
            opacity: index === 0 ? 1 : 1 - (index * 0.02)
          }"
        ></div>
        
        <div 
          class="food"
          :style="{
            width: cellSize * 0.7 + 'px',
            height: cellSize * 0.7 + 'px',
            left: food.x * cellSize + cellSize * 0.15 + 'px',
            top: food.y * cellSize + cellSize * 0.15 + 'px'
          }"
        ></div>

        <div 
          v-if="obstacle"
          class="obstacle"
          :style="{
            width: cellSize * 0.7 + 'px',
            height: cellSize * 0.7 + 'px',
            left: obstacle.x * cellSize + cellSize * 0.15 + 'px',
            top: obstacle.y * cellSize + cellSize * 0.15 + 'px'
          }"
        ></div>

        <div v-if="gameState === 'idle'" class="game-overlay">
          <div class="overlay-content">
            <h2 class="overlay-title">准备开始</h2>
            <p class="overlay-text">使用方向键或 WSAD 控制蛇的移动</p>
            <p class="overlay-text small" v-if="hasObstacles">
              ⚠️ 困难模式：小心随机出现的障碍物！
            </p>
            <button @click="startGame" class="game-button primary-button">
              开始游戏
            </button>
          </div>
        </div>

        <div v-if="gameState === 'paused'" class="game-overlay">
          <div class="overlay-content">
            <h2 class="overlay-title">游戏暂停</h2>
            <p class="overlay-text">当前分数: {{ score }}</p>
            <button @click="pauseGame" class="game-button primary-button">
              继续游戏
            </button>
            <button @click="restartGame" class="game-button secondary-button" style="margin-top: 12px;">
              重新开始
            </button>
          </div>
        </div>

        <div v-if="gameState === 'gameover'" class="game-overlay">
          <div class="overlay-content">
            <h2 class="overlay-title">游戏结束</h2>
            <p class="overlay-text">最终分数: {{ score }}</p>
            <p v-if="score === highScore && score > 0" class="overlay-text highlight">
              🎉 新纪录！
            </p>
            <button @click="restartGame" class="game-button primary-button">
              再来一局
            </button>
          </div>
        </div>
      </div>
    </div>

    <div class="game-controls">
      <div class="control-buttons">
        <template v-if="gameState === 'idle' || gameState === 'gameover'">
          <button @click="startGame" class="game-button primary-button">
            {{ gameState === 'gameover' ? '再来一局' : '开始游戏' }}
          </button>
        </template>
        <template v-else>
          <button @click="pauseGame" class="game-button secondary-button">
            {{ gameState === 'paused' ? '继续' : '暂停' }}
          </button>
          <button @click="restartGame" class="game-button danger-button">
            重新开始
          </button>
        </template>
      </div>

      <div class="mobile-controls">
        <div class="direction-pad">
          <button @click="gameState === 'playing' && changeDirection(DIRECTION.UP)" class="direction-button">
            ▲
          </button>
          <div class="direction-row">
            <button @click="gameState === 'playing' && changeDirection(DIRECTION.LEFT)" class="direction-button">
              ◀
            </button>
            <div class="direction-center"></div>
            <button @click="gameState === 'playing' && changeDirection(DIRECTION.RIGHT)" class="direction-button">
              ▶
            </button>
          </div>
          <button @click="gameState === 'playing' && changeDirection(DIRECTION.DOWN)" class="direction-button">
            ▼
          </button>
        </div>
      </div>

      <div class="game-instructions">
        <p class="instruction-text">
          <strong>键盘控制:</strong> 方向键 或 WSAD | 空格键 暂停
        </p>
        <p class="instruction-text">
          <strong>移动端:</strong> 滑动屏幕 或 使用方向按钮
        </p>
        <p class="instruction-text" v-if="hasObstacles && gameState === 'playing'">
          <strong style="color: #ff6b6b;">⚠️ 困难模式:</strong> 躲避随机出现的障碍物！
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.snake-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
  box-sizing: border-box;
}

.game-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 15px;
}

.score-display {
  display: flex;
  gap: 30px;
}

.score-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 5px;
  font-weight: 500;
}

.score-value {
  font-size: 28px;
  font-weight: 700;
  color: #ffffff;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

.score-value.high-score {
  color: #ffd700;
  text-shadow: 0 0 20px rgba(255, 215, 0, 0.5);
}

.game-title {
  font-size: 36px;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: none;
  letter-spacing: 2px;
}

.difficulty-selector {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.difficulty-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 500;
}

.difficulty-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}

.difficulty-button {
  padding: 8px 20px;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.7);
  border: 2px solid transparent;
}

.difficulty-button:hover {
  background: rgba(255, 255, 255, 0.15);
  color: rgba(255, 255, 255, 0.9);
}

.difficulty-button.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: 0 0 15px rgba(102, 126, 234, 0.5);
}

.difficulty-description {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
  text-align: center;
}

.game-container {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
  background: rgba(0, 0, 0, 0.3);
  border: 3px solid rgba(255, 255, 255, 0.1);
  padding: 12px;
}

.game-canvas {
  position: relative;
  background: linear-gradient(145deg, rgba(20, 20, 30, 0.9), rgba(40, 40, 60, 0.9));
  background-image: 
    linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.05) 1px, transparent 1px);
  background-size: 20px 20px;
  border-radius: 12px;
  padding: 6px;
  box-sizing: border-box;
}

.snake-segment {
  position: absolute;
  border-radius: 4px;
  background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);
  box-shadow: 0 1px 4px rgba(74, 222, 128, 0.4);
  transition: all 0.1s ease;
  z-index: 10;
  box-sizing: border-box;
}

.snake-head {
  background: linear-gradient(135deg, #86efac 0%, #4ade80 100%);
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.6);
  border-radius: 6px;
}

.food {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle, #ff6b6b 0%, #ee5a5a 100%);
  box-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
  animation: pulse 1.5s ease-in-out infinite;
  z-index: 5;
  box-sizing: border-box;
}

.obstacle {
  position: absolute;
  border-radius: 4px;
  background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
  box-shadow: 0 0 10px rgba(139, 92, 246, 0.6);
  animation: obstacle-pulse 1s ease-in-out infinite;
  z-index: 8;
  box-sizing: border-box;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(0.95);
    opacity: 1;
  }
  50% {
    transform: scale(1.05);
    opacity: 0.8;
  }
}

@keyframes obstacle-pulse {
  0%, 100% {
    transform: scale(0.95);
    box-shadow: 0 0 15px rgba(139, 92, 246, 0.6);
  }
  50% {
    transform: scale(1.05);
    box-shadow: 0 0 25px rgba(139, 92, 246, 0.9);
  }
}

.game-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  backdrop-filter: blur(5px);
}

.overlay-content {
  text-align: center;
  padding: 30px;
}

.overlay-title {
  font-size: 32px;
  font-weight: 800;
  color: #ffffff;
  margin-bottom: 15px;
  text-shadow: 0 2px 20px rgba(0, 0, 0, 0.5);
}

.overlay-text {
  font-size: 18px;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 10px;
  font-weight: 500;
}

.overlay-text.small {
  font-size: 14px;
  color: rgba(255, 107, 107, 0.8);
}

.overlay-text.highlight {
  color: #ffd700;
  font-size: 20px;
  animation: bounce 0.6s ease infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-5px); }
}

.game-controls {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  margin-top: 20px;
}

.control-buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  justify-content: center;
}

.game-button {
  padding: 12px 28px;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.game-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
}

.game-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

.primary-button {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.primary-button:hover {
  background: linear-gradient(135deg, #5a6fd6 0%, #6a4190 100%);
}

.secondary-button {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.secondary-button:hover {
  background: linear-gradient(135deg, #e084eb 0%, #e4465b 100%);
}

.danger-button {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a5a 100%);
  color: white;
}

.danger-button:hover {
  background: linear-gradient(135deg, #e85555 0%, #dc4444 100%);
}

.mobile-controls {
  display: none;
  width: 100%;
  justify-content: center;
}

@media (max-width: 768px) {
  .mobile-controls {
    display: flex;
  }
}

.direction-pad {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.direction-button {
  width: 60px;
  height: 60px;
  font-size: 24px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
  color: white;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  border: 2px solid rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.direction-button:active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  transform: scale(0.95);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

.direction-row {
  display: flex;
  gap: 5px;
}

.direction-center {
  width: 60px;
  height: 60px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.game-instructions {
  text-align: center;
  color: rgba(255, 255, 255, 0.6);
  font-size: 14px;
  line-height: 1.8;
  margin-top: 10px;
}

.instruction-text {
  margin: 5px 0;
  font-weight: 400;
}

.instruction-text strong {
  color: rgba(255, 255, 255, 0.8);
  font-weight: 600;
}

@media (max-width: 600px) {
  .snake-game {
    padding: 15px;
  }

  .game-header {
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }

  .score-display {
    gap: 20px;
  }

  .score-value {
    font-size: 24px;
  }

  .game-title {
    font-size: 28px;
  }

  .difficulty-selector {
    padding: 10px;
  }

  .difficulty-buttons {
    gap: 8px;
  }

  .difficulty-button {
    padding: 6px 16px;
    font-size: 13px;
  }

  .overlay-title {
    font-size: 26px;
  }

  .overlay-text {
    font-size: 16px;
  }

  .game-button {
    padding: 10px 24px;
    font-size: 14px;
  }

  .control-buttons {
    flex-direction: column;
    width: 100%;
    max-width: 280px;
  }

  .game-button {
    width: 100%;
  }

  .game-instructions {
    font-size: 12px;
  }
}
</style>
