<template>
  <div class="snake-game">
    <canvas ref="gameCanvas" :width="canvasSize" :height="canvasSize" class="game-canvas"></canvas>
    <div class="score">Score: {{ score }}</div>
    <div class="controls">
      <button @click="startGame">Start Game</button>
      <button @click="slower" :disabled="!isRunning">Slower (-)</button>
      <button @click="faster" :disabled="!isRunning">Faster (+)</button>
      <div class="speed">Speed: {{ speed }} ms</div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const canvasSize = 400;
const tileSize = 20;
// Shyiramo image URLs
const bgImg = new window.Image();
bgImg.src = '/assets/bg.jpg';
const snakeImg = new window.Image();
snakeImg.src = '/assets/snake.png';
const direction = ref('right');
const snake = ref([
  { x: 8, y: 10 },
  { x: 7, y: 10 },
]);
const food = ref({ x: 12, y: 10 });
const score = ref(0);
const intervalId = ref(null);
const speed = ref(290); // ms, initial speed
const minSpeed = 40;
const maxSpeed = 400;
const gameCanvas = ref(null);
const isRunning = ref(false);

function getRandomPosition() {
  return {
    x: Math.floor(Math.random() * (canvasSize / tileSize)),
    y: Math.floor(Math.random() * (canvasSize / tileSize)),
  };
}

function draw() {
  const ctx = gameCanvas.value.getContext('2d');
  // Draw background image if loaded, else fallback color
  if (bgImg.complete && bgImg.naturalWidth > 0) {
    ctx.drawImage(bgImg, 0, 0, canvasSize, canvasSize);
  } else {
    ctx.fillStyle = '#222';
    ctx.fillRect(0, 0, canvasSize, canvasSize);
  }

  // Draw food
  ctx.fillStyle = 'red';
  ctx.fillRect(food.value.x * tileSize, food.value.y * tileSize, tileSize, tileSize);

  // Draw snake with image if loaded, else fallback color
  snake.value.forEach(part => {
    if (snakeImg.complete && snakeImg.naturalWidth > 0) {
      ctx.drawImage(snakeImg, part.x * tileSize, part.y * tileSize, tileSize, tileSize);
    } else {
      ctx.fillStyle = 'lime';
      ctx.fillRect(part.x * tileSize, part.y * tileSize, tileSize, tileSize);
    }
  });
}

function moveSnake() {
  const head = { ...snake.value[0] };
  if (direction.value === 'right') head.x++;
  else if (direction.value === 'left') head.x--;
  else if (direction.value === 'up') head.y--;
  else if (direction.value === 'down') head.y++;

  // Check collision with wall
  if (
    head.x < 0 || head.x >= canvasSize / tileSize ||
    head.y < 0 || head.y >= canvasSize / tileSize
  ) {
    stopGame();
    return;
  }

  // Check collision with self
  if (snake.value.some(part => part.x === head.x && part.y === head.y)) {
    stopGame();
    return;
  }

  snake.value.unshift(head);

  // Check if food eaten
  if (head.x === food.value.x && head.y === food.value.y) {
    score.value++;
    food.value = getRandomPosition();
  } else {
    snake.value.pop();
  }

  draw();
}

function startGame() {
  direction.value = 'right';
  snake.value = [
    { x: 8, y: 10 },
    { x: 7, y: 10 },
  ];
  food.value = getRandomPosition();
  score.value = 0;
  isRunning.value = true;
  draw();
  if (intervalId.value) clearInterval(intervalId.value);
  intervalId.value = setInterval(moveSnake, speed.value);
}

function updateInterval() {
  if (intervalId.value) clearInterval(intervalId.value);
  if (isRunning.value) {
    intervalId.value = setInterval(moveSnake, speed.value);
  }
}

function faster() {
  if (speed.value > minSpeed) {
    speed.value -= 20;
    updateInterval();
  }
}

function slower() {
  if (speed.value < maxSpeed) {
    speed.value += 20;
    updateInterval();
  }
}

function stopGame() {
  isRunning.value = false;
  clearInterval(intervalId.value);
  alert('Game Over! Score: ' + score.value);
}

function handleKey(e) {
  if (!isRunning.value) return;
  if (e.key === 'ArrowUp' && direction.value !== 'down') direction.value = 'up';
  else if (e.key === 'ArrowDown' && direction.value !== 'up') direction.value = 'down';
  else if (e.key === 'ArrowLeft' && direction.value !== 'right') direction.value = 'left';
  else if (e.key === 'ArrowRight' && direction.value !== 'left') direction.value = 'right';
  else if (e.key === '+' || e.key === '=') faster();
  else if (e.key === '-') slower();
}

onMounted(() => {
  window.addEventListener('keydown', handleKey);
  draw();
});
onUnmounted(() => {
  window.removeEventListener('keydown', handleKey);
  clearInterval(intervalId.value);
});
</script>

<style scoped>
.snake-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 30px;
}
.game-canvas {
  border: 2px solid #a53636;
  background: #222;
  /* background image is drawn in canvas, not here */
}
.score {
  margin: 10px;
  font-size: 18px;
  color: #fff;
}
.controls button {
  padding: 8px 20px;
  font-size: 16px;
  margin-top: 10px;
  cursor: pointer;
}

  .speed {
    margin-top: 5px;
    color: #fff;
    font-size: 15px;
  }
</style>