<!--
 * Copyright (c) 2025, @aquamarine5 (@海蓝色的咕咕鸽). All Rights Reserved.
 * Author: aquamarine5@163.com (Github: https://github.com/aquamarine5) and Brainspark (previously RenegadeCreation)
 * Repository: https://github.com/aquamarine5/PizzaHutBirthdayLottery
-->
<script setup>
import { ref, computed, onMounted } from 'vue';

// Prize configuration
// Total 20 segments
const prizes = [
  // 特等奖 1个
  { name: '特等奖', type: 'grand', bg: '#E31837', text: '#FFD700' },
  // 一等奖 2个
  { name: '一等奖', type: 'first', bg: '#FF4136', text: '#FFFFFF' },
  { name: '一等奖', type: 'first', bg: '#FF4136', text: '#FFFFFF' },
  // 二等奖 3个
  { name: '二等奖', type: 'second', bg: '#FF851B', text: '#FFFFFF' },
  { name: '二等奖', type: 'second', bg: '#FF851B', text: '#FFFFFF' },
  { name: '二等奖', type: 'second', bg: '#FF851B', text: '#FFFFFF' },
  // 再抽一次 5个
  { name: '再抽一次', type: 'again', bg: '#2ECC40', text: '#FFFFFF' },
  { name: '再抽一次', type: 'again', bg: '#2ECC40', text: '#FFFFFF' },
  { name: '再抽一次', type: 'again', bg: '#2ECC40', text: '#FFFFFF' },
  { name: '再抽一次', type: 'again', bg: '#2ECC40', text: '#FFFFFF' },
  { name: '再抽一次', type: 'again', bg: '#2ECC40', text: '#FFFFFF' },
  // 无奖励 9个
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
  { name: '无奖励', type: 'none', bg: '#FFFFFF', text: '#666666' },
];

const drawCount = ref(1);
const step = ref(0); // 0: initial, 1: after first draw, 2: finished
const rotation = ref(0);
const isSpinning = ref(false);
const resultMessage = ref('');
const isLoading = ref(true);

// Page loading delay
onMounted(() => {
  setTimeout(() => {
    isLoading.value = false;
  }, 1215);
});

// Generate conic-gradient string
const wheelBackground = computed(() => {
  let gradient = 'conic-gradient(';
  const segmentAngle = 360 / prizes.length;
  prizes.forEach((prize, index) => {
    const start = index * segmentAngle;
    const end = (index + 1) * segmentAngle;
    gradient += `${prize.bg} ${start}deg ${end}deg, `;
  });
  return gradient.slice(0, -2) + ')';
});

const startDraw = () => {
  if (isSpinning.value || drawCount.value <= 0) return;

  isSpinning.value = true;
  resultMessage.value = '';

  // Determine target based on fixed logic
  let targetType = '';
  if (step.value === 0) {
    targetType = 'again';
  } else if (step.value === 1) {
    targetType = 'grand';
  } else {
    isSpinning.value = false;
    return;
  }

  // Find valid indices for the target type
  const indices = prizes.map((p, i) => p.type === targetType ? i : -1).filter(i => i !== -1);
  // Pick a random index among the valid ones
  const targetIndex = indices[Math.floor(Math.random() * indices.length)];

  // Calculate rotation
  const segmentAngle = 360 / prizes.length;
  // Add a small random offset to make it look more natural, but keep it within the segment
  // Segment is 18 degrees. Center is at +9. Range is 0 to 18.
  // Safe range from center: +/- 4 degrees.
  const randomOffset = (Math.random() - 0.5) * 8;
  const targetCenterAngle = targetIndex * segmentAngle + segmentAngle / 2 + randomOffset;

  const spins = 8; // Increase spins for better effect
  const currentRotation = rotation.value;
  const currentMod = currentRotation % 360;

  let targetAlignment = 360 - targetCenterAngle;

  let delta = targetAlignment - currentMod;
  if (delta < 0) delta += 360;

  const finalRotation = currentRotation + (spins * 360) + delta;

  rotation.value = finalRotation; setTimeout(() => {
    isSpinning.value = false;
    if (step.value === 0) {
      resultMessage.value = '恭喜您获得：再抽一次！';
      drawCount.value = 1;
      step.value = 1;
    } else if (step.value === 1) {
      resultMessage.value = '恭喜您获得：特等奖！';
      drawCount.value = 0;
      step.value = 2;
    }
  }, 3000);
};
</script>

<template>
  <div class="container">
    <div v-if="isLoading" class="loading-screen">
      <div class="spinner"></div>
    </div>
    <template v-else>
      <a href="https://github.com/aquamarine5/PizzaHutBirthdayLottery" target="_blank" class="rules-link">活动规则</a>
      <h1 class="title">必胜客冬日有礼</h1>

      <div class="wheel-container">
        <div class="pointer"></div>
        <div class="wheel" :style="{
          background: wheelBackground,
          transform: `rotate(${rotation}deg)`,
          transition: isSpinning ? 'transform 3s cubic-bezier(0.25, 0.1, 0.25, 1)' : 'none'
        }">
          <div v-for="(prize, index) in prizes" :key="index" class="segment-text" :style="{
            transform: `rotate(${index * (360 / prizes.length) + (360 / prizes.length / 2)}deg) translateY(-120px)`,
            color: prize.text
          }">
            {{ prize.name }}
          </div>
        </div>
      </div>

      <div class="controls">
        <p class="info">剩余抽奖次数: {{ drawCount }}</p>
        <button class="draw-btn" @click="startDraw" :disabled="isSpinning || drawCount <= 0">
          {{ isSpinning ? '抽奖中...' : (drawCount > 0 ? '立即抽奖' : '次数用尽') }}
        </button>
        <p v-if="resultMessage" class="result">{{ resultMessage }}</p>
      </div>
    </template>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: 'Arial', sans-serif;
  background-image: linear-gradient(rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.8)), url('/bg.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  min-height: 100vh;
  padding-top: 20px;
  position: relative;
}

.loading-screen {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(255, 255, 255, 0.9);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #E31837;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
}

.title {
  color: #E31837;
  margin-bottom: 20px;
}

.wheel-container {
  position: relative;
  width: 300px;
  height: 300px;
  margin-bottom: 30px;
}

.pointer {
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 15px solid transparent;
  border-right: 15px solid transparent;
  border-top: 25px solid #333;
  z-index: 10;
}

.wheel {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  position: relative;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
  border: 5px solid #fff;
  box-sizing: border-box;
}

.segment-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform-origin: 0 0;
  font-size: 12px;
  font-weight: bold;
  width: 20px;
  text-align: center;
  white-space: nowrap;
  margin-top: -9px;
  margin-left: -10px;
  line-height: 1;
  writing-mode: vertical-rl;
  text-orientation: upright;
}

.controls {
  text-align: center;
}

.info {
  font-size: 18px;
  margin-bottom: 10px;
  font-weight: bold;
  color: #333;
}

.draw-btn {
  background-color: #E31837;
  color: white;
  border: none;
  padding: 10px 30px;
  font-size: 18px;
  border-radius: 25px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.draw-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.draw-btn:hover:not(:disabled) {
  background-color: #c1122e;
}

.result {
  margin-top: 20px;
  font-size: 20px;
  font-weight: bold;
  color: #E31837;
}

.rules-link {
  position: absolute;
  top: 20px;
  right: 20px;
  color: #E31837;
  text-decoration: none;
  font-weight: bold;
  font-size: 14px;
  background: rgba(255, 255, 255, 0.9);
  padding: 5px 10px;
  border-radius: 15px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
</style>
