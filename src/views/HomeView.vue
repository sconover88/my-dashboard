<script setup lang="ts">
import { ref, computed } from 'vue'
import { Bar, Line } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  BarElement,
  Filler,
  Tooltip,
  Legend,
} from 'chart.js'
import metricsData from '../data/metrics.json'

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  BarElement,
  Filler,
  Tooltip,
  Legend,
)

interface MonthData {
  month: string
  year: number
  revenue: number
  visitors: number
  conversions: number
  orders: number
}

const data: MonthData[] = metricsData as MonthData[]
const months = ['All', ...data.map((d) => d.month)]
const selectedMonth = ref('All')

const filteredData = computed(() => {
  if (selectedMonth.value === 'All') return data
  return data.filter((d) => d.month === selectedMonth.value)
})

const selectedIndex = computed(() =>
  data.findIndex((d) => d.month === selectedMonth.value),
)

// Summary card values
const totalRevenue = computed(() =>
  filteredData.value.reduce((sum, d) => sum + d.revenue, 0),
)
const totalVisitors = computed(() =>
  filteredData.value.reduce((sum, d) => sum + d.visitors, 0),
)
const avgConversions = computed(() => {
  const arr = filteredData.value
  return arr.reduce((sum, d) => sum + d.conversions, 0) / arr.length
})
const totalOrders = computed(() =>
  filteredData.value.reduce((sum, d) => sum + d.orders, 0),
)

// Change from previous month
function getChange(key: keyof MonthData): number | null {
  const idx = selectedIndex.value
  if (selectedMonth.value === 'All' || idx <= 0) return null
  const curr = data[idx][key] as number
  const prev = data[idx - 1][key] as number
  if (prev === 0) return null
  return ((curr - prev) / prev) * 100
}

const revenueChange = computed(() => getChange('revenue'))
const visitorsChange = computed(() => getChange('visitors'))
const conversionsChange = computed(() => getChange('conversions'))
const ordersChange = computed(() => getChange('orders'))

function formatCurrency(value: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(value)
}

function formatNumber(value: number): string {
  return new Intl.NumberFormat('en-US').format(value)
}

// Chart colors
const primaryColor = '#7C4DFF'
const secondaryColor = '#448AFF'
const accentColor = '#69F0AE'

// Chart options shared
const chartFont = { family: "'Roboto', sans-serif", size: 12 }
const gridColor = 'rgba(255,255,255,0.06)'
const tickColor = 'rgba(255,255,255,0.5)'

// Revenue bar chart
const revenueChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.revenue)
  const bgColors = data.map((_, i) => {
    if (selectedMonth.value === 'All') return primaryColor
    return i === selectedIndex.value ? primaryColor : 'rgba(124,77,255,0.15)'
  })
  return {
    labels,
    datasets: [
      {
        label: 'Revenue',
        data: values,
        backgroundColor: bgColors,
        borderRadius: 4,
        borderSkipped: false as const,
      },
    ],
  }
})

const revenueChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) =>
          `Revenue: ${new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', minimumFractionDigits: 0 }).format(ctx.parsed.y)}`,
      },
    },
  },
  scales: {
    x: {
      grid: { display: false },
      ticks: { color: tickColor, font: chartFont },
    },
    y: {
      grid: { color: gridColor },
      ticks: {
        color: tickColor,
        font: chartFont,
        callback: (value: any) => `$${(value / 1000).toFixed(0)}k`,
      },
    },
  },
}

// Visitors line chart
const visitorsChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.visitors)
  const pointBg = data.map((_, i) => {
    if (selectedMonth.value === 'All') return secondaryColor
    return i === selectedIndex.value ? secondaryColor : 'transparent'
  })
  const pointRadius = data.map((_, i) => {
    if (selectedMonth.value === 'All') return 4
    return i === selectedIndex.value ? 6 : 0
  })
  return {
    labels,
    datasets: [
      {
        label: 'Visitors',
        data: values,
        borderColor: secondaryColor,
        backgroundColor: 'rgba(68,138,255,0.08)',
        pointBackgroundColor: pointBg,
        pointRadius,
        tension: 0.3,
        fill: false,
        borderWidth: 2,
      },
    ],
  }
})

const visitorsChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) =>
          `Visitors: ${new Intl.NumberFormat('en-US').format(ctx.parsed.y)}`,
      },
    },
  },
  scales: {
    x: {
      grid: { display: false },
      ticks: { color: tickColor, font: chartFont },
    },
    y: {
      grid: { color: gridColor },
      ticks: {
        color: tickColor,
        font: chartFont,
        callback: (value: any) => `${(value / 1000).toFixed(0)}k`,
      },
    },
  },
}

// Conversions area chart
const conversionsChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.conversions)
  const pointBg = data.map((_, i) => {
    if (selectedMonth.value === 'All') return accentColor
    return i === selectedIndex.value ? accentColor : 'transparent'
  })
  const pointRadius = data.map((_, i) => {
    if (selectedMonth.value === 'All') return 4
    return i === selectedIndex.value ? 6 : 0
  })
  return {
    labels,
    datasets: [
      {
        label: 'Conversion Rate',
        data: values,
        borderColor: accentColor,
        backgroundColor: 'rgba(105,240,174,0.10)',
        pointBackgroundColor: pointBg,
        pointRadius,
        tension: 0.3,
        fill: true,
        borderWidth: 2,
      },
    ],
  }
})

const conversionsChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) => `Conversion: ${ctx.parsed.y}%`,
      },
    },
  },
  scales: {
    x: {
      grid: { display: false },
      ticks: { color: tickColor, font: chartFont },
    },
    y: {
      grid: { color: gridColor },
      ticks: {
        color: tickColor,
        font: chartFont,
        callback: (value: any) => `${value}%`,
      },
      min: 0,
      max: 6,
    },
  },
}
</script>

<template>
  <v-app-bar flat color="surface" elevation="0" class="border-b">
    <v-app-bar-title class="text-h6 font-weight-bold">
      <v-icon icon="mdi-view-dashboard" class="mr-2" />
      Dashboard
    </v-app-bar-title>

    <template #append>
      <v-select
        v-model="selectedMonth"
        :items="months"
        density="compact"
        variant="outlined"
        hide-details
        style="max-width: 160px"
        label="Month"
      />
    </template>
  </v-app-bar>

  <v-main>
    <v-container fluid class="pa-6">
      <!-- Summary Cards -->
      <v-row class="mb-2">
        <v-col cols="12" sm="6" lg="3">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-caption text-medium-emphasis mb-1">Revenue</div>
            <div class="text-h5 font-weight-bold">{{ formatCurrency(totalRevenue) }}</div>
            <div v-if="revenueChange !== null" class="text-caption mt-1">
              <v-icon
                :icon="revenueChange >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down'"
                :color="revenueChange >= 0 ? 'success' : 'error'"
                size="small"
              />
              <span :class="revenueChange >= 0 ? 'text-success' : 'text-error'">
                {{ Math.abs(revenueChange).toFixed(1) }}%
              </span>
              <span class="text-medium-emphasis"> vs prev month</span>
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-caption text-medium-emphasis mb-1">Visitors</div>
            <div class="text-h5 font-weight-bold">{{ formatNumber(totalVisitors) }}</div>
            <div v-if="visitorsChange !== null" class="text-caption mt-1">
              <v-icon
                :icon="visitorsChange >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down'"
                :color="visitorsChange >= 0 ? 'success' : 'error'"
                size="small"
              />
              <span :class="visitorsChange >= 0 ? 'text-success' : 'text-error'">
                {{ Math.abs(visitorsChange).toFixed(1) }}%
              </span>
              <span class="text-medium-emphasis"> vs prev month</span>
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-caption text-medium-emphasis mb-1">Conversions</div>
            <div class="text-h5 font-weight-bold">{{ avgConversions.toFixed(1) }}%</div>
            <div v-if="conversionsChange !== null" class="text-caption mt-1">
              <v-icon
                :icon="conversionsChange >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down'"
                :color="conversionsChange >= 0 ? 'success' : 'error'"
                size="small"
              />
              <span :class="conversionsChange >= 0 ? 'text-success' : 'text-error'">
                {{ Math.abs(conversionsChange).toFixed(1) }}%
              </span>
              <span class="text-medium-emphasis"> vs prev month</span>
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-caption text-medium-emphasis mb-1">Orders</div>
            <div class="text-h5 font-weight-bold">{{ formatNumber(totalOrders) }}</div>
            <div v-if="ordersChange !== null" class="text-caption mt-1">
              <v-icon
                :icon="ordersChange >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down'"
                :color="ordersChange >= 0 ? 'success' : 'error'"
                size="small"
              />
              <span :class="ordersChange >= 0 ? 'text-success' : 'text-error'">
                {{ Math.abs(ordersChange).toFixed(1) }}%
              </span>
              <span class="text-medium-emphasis"> vs prev month</span>
            </div>
          </v-card>
        </v-col>
      </v-row>

      <!-- Charts Row: Revenue Bar + Visitors Line -->
      <v-row class="mb-2">
        <v-col cols="12" md="6">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Monthly Revenue</div>
            <div style="height: 280px">
              <Bar :data="revenueChartData" :options="revenueChartOptions" />
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" md="6">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Visitors Over Time</div>
            <div style="height: 280px">
              <Line :data="visitorsChartData" :options="visitorsChartOptions" />
            </div>
          </v-card>
        </v-col>
      </v-row>

      <!-- Full-width Conversions Area Chart -->
      <v-row>
        <v-col cols="12">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Conversion Rate Trend</div>
            <div style="height: 260px">
              <Line :data="conversionsChartData" :options="conversionsChartOptions" />
            </div>
          </v-card>
        </v-col>
      </v-row>
    </v-container>
  </v-main>
</template>
