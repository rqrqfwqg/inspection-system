<template>
  <view class="page">
    <view class="cal-card">
      <view class="cal-head">
        <view class="nav-btn" @tap="prevMonth">‹</view>
        <view class="month-title">{{ viewYear }}年{{ viewMonth + 1 }}月</view>
        <view class="nav-btn" @tap="nextMonth">›</view>
      </view>
      <view class="today-bar" @tap="goToday">回到本月</view>

      <view class="week-row">
        <view class="week-cell" v-for="w in weekDays" :key="w">{{ w }}</view>
      </view>

      <view class="grid">
        <view
          v-for="(c, i) in cells"
          :key="i"
          class="cell"
          :class="{ empty: c.empty, today: c.isToday }"
        >
          <block v-if="!c.empty">
            <view class="d-num">{{ c.day }}</view>
            <view class="d-shift" :class="shiftClass(c.shift)">{{ c.shift }}</view>
          </block>
        </view>
      </view>
    </view>

    <view class="legend card">
      <view class="lg-item"><view class="lg-dot early"></view><text>早班</text></view>
      <view class="lg-item"><view class="lg-dot night"></view><text>夜班</text></view>
      <view class="lg-item"><view class="lg-dot off"></view><text>休息</text></view>
    </view>

    <view class="rule card">
      <view class="rule-title">排班规则</view>
      <view class="rule-line">4 天一轮：早班 → 夜班 → 休息 → 休息，循环往复。</view>
      <view class="rule-line">起算日：2026 年 11 月 26 日为早班。</view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { onShow } from '@dcloudio/uni-app'
import { useAuthStore } from '@/store/auth'
import { showToast } from '@/utils/feedback'

/** 仅此账号可见（用户指定） */
const ALLOWED_PHONE = '13570383740'
const auth = useAuthStore()

const weekDays = ['一', '二', '三', '四', '五', '六', '日']
type Shift = '早班' | '夜班' | '休息'
/** 基准日：2026-11-26 = 早班（dayIndex 0） */
const BASE = new Date(2026, 10, 26)

const today = new Date()
const viewYear = ref(today.getFullYear())
const viewMonth = ref(today.getMonth())

interface Cell {
  empty?: boolean
  day?: number
  shift?: Shift
  isToday?: boolean
}

/** 只取年月日算天数序号，避开时区/夏令时干扰 */
function dayNumber(d: Date): number {
  return Math.floor(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()) / 86400000)
}

/** 4 天循环：偏移 mod 4 → 0 早班 / 1 夜班 / 2、3 休息 */
function shiftOf(d: Date): Shift {
  const offset = dayNumber(d) - dayNumber(BASE)
  const mod = ((offset % 4) + 4) % 4
  return mod === 0 ? '早班' : mod === 1 ? '夜班' : '休息'
}

const cells = computed<Cell[]>(() => {
  const first = new Date(viewYear.value, viewMonth.value, 1)
  const startWeek = (first.getDay() + 6) % 7 // 周一=0 ... 周日=6
  const days = new Date(viewYear.value, viewMonth.value + 1, 0).getDate()
  const arr: Cell[] = []
  for (let i = 0; i < startWeek; i++) arr.push({ empty: true })
  const tNum = dayNumber(today)
  for (let d = 1; d <= days; d++) {
    const date = new Date(viewYear.value, viewMonth.value, d)
    arr.push({ day: d, shift: shiftOf(date), isToday: dayNumber(date) === tNum })
  }
  return arr
})

function shiftClass(s?: Shift): string {
  if (s === '早班') return 'early'
  if (s === '夜班') return 'night'
  return 'off'
}

function prevMonth() {
  let y = viewYear.value
  let m = viewMonth.value - 1
  if (m < 0) { m = 11; y-- }
  viewYear.value = y
  viewMonth.value = m
}

function nextMonth() {
  let y = viewYear.value
  let m = viewMonth.value + 1
  if (m > 11) { m = 0; y++ }
  viewYear.value = y
  viewMonth.value = m
}

function goToday() {
  viewYear.value = today.getFullYear()
  viewMonth.value = today.getMonth()
}

/** 页面内二次校验：非授权账号即使直接跳路由也进不来 */
onShow(() => {
  if (auth.user?.phone !== ALLOWED_PHONE) {
    showToast('无权访问该页面', 'none')
    setTimeout(() => uni.navigateBack(), 800)
  }
})
</script>

<style scoped lang="scss">
.page {
  min-height: 100vh;
  background: $tm-bg;
  padding: 24rpx;
}
.card,
.cal-card {
  background: $tm-card-bg;
  border-radius: $tm-radius;
  box-shadow: $tm-shadow-card;
}
.cal-card {
  padding: 24rpx 16rpx;
  margin-bottom: 24rpx;
}
.cal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 8rpx 8rpx;
}
.nav-btn {
  width: 72rpx;
  height: 72rpx;
  line-height: 64rpx;
  text-align: center;
  font-size: 48rpx;
  color: $tm-primary;
}
.month-title {
  font-size: 34rpx;
  font-weight: 700;
  color: $tm-text;
}
.today-bar {
  text-align: center;
  font-size: 24rpx;
  color: $tm-primary;
  padding: 4rpx 0 20rpx;
}
.week-row {
  display: flex;
}
.week-cell {
  width: 14.285%;
  text-align: center;
  font-size: 24rpx;
  color: $tm-text-secondary;
  padding: 12rpx 0;
}
.grid {
  display: flex;
  flex-wrap: wrap;
}
.cell {
  width: 14.285%;
  min-height: 120rpx;
  padding: 10rpx 2rpx;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
  border-top: 1rpx solid $tm-border-light;
}
.cell.empty {
  visibility: hidden;
}
.d-num {
  font-size: 28rpx;
  color: $tm-text;
  line-height: 44rpx;
  width: 44rpx;
  height: 44rpx;
  text-align: center;
}
.cell.today .d-num {
  color: #fff;
  background: $tm-primary;
  border-radius: 50%;
}
.d-shift {
  margin-top: 8rpx;
  font-size: 20rpx;
  line-height: 1.2;
  padding: 4rpx 8rpx;
  border-radius: 8rpx;
  white-space: nowrap;
}
.d-shift.early {
  color: #1989fa;
  background: #e8f3ff;
}
.d-shift.night {
  color: #7b4dff;
  background: #f3ecff;
}
.d-shift.off {
  color: #07c160;
  background: #e8f8ef;
}

.legend {
  display: flex;
  justify-content: space-around;
  padding: 24rpx;
  margin-bottom: 24rpx;
}
.lg-item {
  display: flex;
  align-items: center;
  gap: 12rpx;
  font-size: 24rpx;
  color: $tm-text-secondary;
}
.lg-dot {
  width: 22rpx;
  height: 22rpx;
  border-radius: 50%;
}
.lg-dot.early { background: #1989fa; }
.lg-dot.night { background: #7b4dff; }
.lg-dot.off { background: #07c160; }

.rule {
  padding: 24rpx;
}
.rule-title {
  font-size: 28rpx;
  font-weight: 700;
  color: $tm-text;
  margin-bottom: 12rpx;
}
.rule-line {
  font-size: 24rpx;
  color: $tm-text-secondary;
  line-height: 1.8;
}
</style>
