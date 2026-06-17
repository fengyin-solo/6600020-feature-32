<template>
  <div class="flex h-screen">
    <!-- Sidebar -->
    <div class="w-64 bg-gray-900 p-4 flex flex-col gap-3 border-r border-gray-800 overflow-y-auto">
      <h1 class="text-lg font-bold text-orange-400">Modbus 工业监控</h1>
      <div class="flex gap-2">
        <button @click="startPoll" :disabled="store.isPolling" class="flex-1 bg-green-700 py-1.5 rounded text-xs hover:bg-green-600 disabled:opacity-50">
          {{ store.isPolling ? '采集中...' : '开始采集' }}
        </button>
        <button @click="stopPoll" :disabled="!store.isPolling" class="flex-1 bg-red-700 py-1.5 rounded text-xs hover:bg-red-600 disabled:opacity-50">
          停止
        </button>
      </div>
      <div>
        <label class="text-gray-400 text-xs">轮询间隔: {{ store.pollInterval }}ms</label>
        <input type="range" v-model.number="store.pollInterval" min="200" max="5000" step="100" class="w-full" />
      </div>

      <h3 class="text-gray-400 text-xs mt-2">设备列表</h3>
      <div v-for="d in store.devices" :key="d.id" @click="store.selectedDevice = d"
        class="bg-gray-800 rounded p-2 cursor-pointer text-sm"
        :class="store.selectedDevice?.id === d.id ? 'ring-1 ring-orange-500' : ''">
        <div class="flex justify-between">
          <span>{{ d.name }}</span>
          <span class="w-2 h-2 rounded-full mt-1.5" :class="d.online ? 'bg-green-500' : 'bg-red-500'"></span>
        </div>
        <div class="text-xs text-gray-500">{{ d.ip }}:{{ d.port }} [{{ d.slaveId }}]</div>
      </div>

      <div v-if="store.criticalAlarms.length" class="bg-red-900/50 rounded p-2 mt-2">
        <h4 class="text-red-400 text-xs font-bold">⚠ 严重告警 {{ store.criticalAlarms.length }}</h4>
        <div v-for="a in store.criticalAlarms.slice(0, 3)" :key="a.id" class="text-xs text-red-300 mt-1 truncate">
          {{ a.message }}
        </div>
      </div>

      <div class="text-xs text-gray-600 mt-auto">
        在线: {{ store.onlineDevices.length }}/{{ store.devices.length }}
      </div>
    </div>

    <!-- Main Dashboard -->
    <div class="flex-1 flex flex-col gap-3 p-4 overflow-y-auto">
      <!-- Register Gauges -->
      <div class="grid grid-cols-4 gap-3">
        <template v-for="d in store.devices" :key="d.id">
          <div v-for="r in d.registers" :key="`${d.id}_${r.address}`"
            class="rounded-xl p-3 transition-all duration-300"
            :class="[
              !store.isPolling && store.stoppedAt ? 'bg-gray-800/60 border border-gray-700' : 'bg-gray-900',
              !store.isPolling && store.stoppedAt ? 'opacity-80' : ''
            ]">
            <div class="flex items-center justify-between">
              <div class="text-xs text-gray-400">{{ d.name }}</div>
              <div v-if="!store.isPolling && store.stoppedAt" class="flex items-center gap-1 text-[10px] text-gray-500 bg-gray-800 px-1.5 py-0.5 rounded">
                <span class="w-1.5 h-1.5 rounded-full bg-gray-500"></span>
                已停止
              </div>
              <div v-else class="flex items-center gap-1 text-[10px] text-green-400 bg-gray-800 px-1.5 py-0.5 rounded">
                <span class="w-1.5 h-1.5 rounded-full bg-green-400 animate-pulse"></span>
                实时
              </div>
            </div>
            <div class="text-2xl font-bold mt-1" :class="[
              !store.isPolling && store.stoppedAt ? 'text-gray-400' : (d.online ? 'text-orange-400' : 'text-gray-600')
            ]">
              {{ typeof r.value === 'number' ? r.value.toFixed(r.value > 100 ? 0 : 1) : r.value ? 'ON' : 'OFF' }}
            </div>
            <div class="text-xs mt-0.5" :class="!store.isPolling && store.stoppedAt ? 'text-gray-600' : 'text-gray-500'">
              {{ r.name }} {{ r.unit }}
            </div>
            <div v-if="!store.isPolling && store.stoppedAt" class="text-[10px] text-gray-600 mt-1 border-t border-gray-700/50 pt-1">
              最后采样: {{ new Date(r.updatedAt).toLocaleTimeString() }}
            </div>
          </div>
        </template>
      </div>

      <!-- Chart -->
      <div class="rounded-xl p-3 flex-1 transition-all duration-300"
        :class="!store.isPolling && store.stoppedAt ? 'bg-gray-900/60 border border-gray-700' : 'bg-gray-900'">
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-sm" :class="!store.isPolling && store.stoppedAt ? 'text-gray-500' : 'text-gray-400'">
            {{ store.isPolling ? '实时趋势' : '历史趋势' }} — {{ store.selectedDevice?.name || '选择设备' }}
          </h3>
          <div v-if="!store.isPolling && store.stoppedAt" class="flex items-center gap-2 text-[11px] text-gray-500">
            <span class="flex items-center gap-1">
              <span class="w-1.5 h-1.5 rounded-full bg-gray-500"></span>
              已停止
            </span>
            <span>停止于 {{ new Date(store.stoppedAt).toLocaleTimeString() }}</span>
          </div>
          <div v-else class="flex items-center gap-1 text-[11px] text-green-400">
            <span class="w-1.5 h-1.5 rounded-full bg-green-400 animate-pulse"></span>
            实时采集中
          </div>
        </div>
        <TrendChart />
      </div>

      <!-- Alarm List -->
      <div class="bg-gray-900 rounded-xl p-3 max-h-48 overflow-y-auto">
        <h3 class="text-sm text-gray-400 mb-2">告警记录</h3>
        <div v-for="a in store.alarms.slice(0, 10)" :key="a.id"
          class="flex justify-between text-xs bg-gray-800 rounded p-2 mb-1"
          :class="{ 'border-l-4 border-red-500': a.level === 'critical', 'border-l-4 border-yellow-500': a.level === 'warning' }">
          <span>{{ a.message }}</span>
          <div class="flex gap-2">
            <span class="text-gray-500">{{ new Date(a.timestamp).toLocaleTimeString() }}</span>
            <button v-if="!a.acknowledged" @click="store.acknowledgeAlarm(a.id)" class="text-blue-400 hover:underline">确认</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { useModbusStore } from './store/modbus'
import TrendChart from './components/TrendChart.vue'

const store = useModbusStore()
let timer: number | null = null

function startPoll() {
  store.isPolling = true
  timer = window.setInterval(() => store.simulatePoll(), store.pollInterval)
}

function stopPoll() {
  store.isPolling = false
  store.stoppedAt = Date.now()
  if (timer) { clearInterval(timer); timer = null }
}

onMounted(() => store.initMockDevices())
onUnmounted(() => stopPoll())
</script>
