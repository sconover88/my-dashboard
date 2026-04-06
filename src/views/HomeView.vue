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
import MetricCard from '../components/MetricCard.vue'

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
  shipmentVolume: number
  onTimeDeliveryRate: number
  regionalPerformance: {
    northeast: number
    southeast: number
    midwest: number
    west: number
  }
  openExceptions: number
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
const warningColor = '#FFD740'
const errorColor = '#FF5252'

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

// Shipment volume line chart
const shipmentChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.shipmentVolume)
  const pointBg = data.map((_, i) => {
    if (selectedMonth.value === 'All') return warningColor
    return i === selectedIndex.value ? warningColor : 'transparent'
  })
  const pointRadius = data.map((_, i) => {
    if (selectedMonth.value === 'All') return 4
    return i === selectedIndex.value ? 6 : 0
  })
  return {
    labels,
    datasets: [
      {
        label: 'Shipment Volume',
        data: values,
        borderColor: warningColor,
        backgroundColor: 'rgba(255,215,64,0.08)',
        pointBackgroundColor: pointBg,
        pointRadius,
        tension: 0.3,
        fill: false,
        borderWidth: 2,
      },
    ],
  }
})

const shipmentChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) =>
          `Shipments: ${new Intl.NumberFormat('en-US').format(ctx.parsed.y)}`,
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
        callback: (value: any) => `${(value / 1000).toFixed(1)}k`,
      },
    },
  },
}

// On-time delivery bar chart
const deliveryChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.onTimeDeliveryRate)
  const bgColors = data.map((_, i) => {
    if (selectedMonth.value === 'All') return accentColor
    return i === selectedIndex.value ? accentColor : 'rgba(105,240,174,0.15)'
  })
  return {
    labels,
    datasets: [
      {
        label: 'On-Time Delivery',
        data: values,
        backgroundColor: bgColors,
        borderRadius: 4,
        borderSkipped: false as const,
      },
    ],
  }
})

const deliveryChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) => `On-Time: ${ctx.parsed.y}%`,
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
      min: 80,
      max: 100,
    },
  },
}

// Open exceptions line chart
const exceptionsChartData = computed(() => {
  const labels = data.map((d) => d.month)
  const values = data.map((d) => d.openExceptions)
  const pointBg = data.map((_, i) => {
    if (selectedMonth.value === 'All') return errorColor
    return i === selectedIndex.value ? errorColor : 'transparent'
  })
  const pointRadius = data.map((_, i) => {
    if (selectedMonth.value === 'All') return 4
    return i === selectedIndex.value ? 6 : 0
  })
  return {
    labels,
    datasets: [
      {
        label: 'Open Exceptions',
        data: values,
        borderColor: errorColor,
        backgroundColor: 'rgba(255,82,82,0.08)',
        pointBackgroundColor: pointBg,
        pointRadius,
        tension: 0.3,
        fill: false,
        borderWidth: 2,
      },
    ],
  }
})

const exceptionsChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: (ctx: any) => `Exceptions: ${ctx.parsed.y}`,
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
      },
    },
  },
}

// Regional performance data
const regions = ['northeast', 'southeast', 'midwest', 'west'] as const
const regionLabels: Record<string, string> = {
  northeast: 'Northeast',
  southeast: 'Southeast',
  midwest: 'Midwest',
  west: 'West',
}
const regionColors: Record<string, string> = {
  northeast: primaryColor,
  southeast: secondaryColor,
  midwest: warningColor,
  west: accentColor,
}

const regionalTotals = computed(() => {
  const totals: Record<string, number> = { northeast: 0, southeast: 0, midwest: 0, west: 0 }
  for (const d of filteredData.value) {
    for (const r of regions) {
      totals[r] += d.regionalPerformance[r]
    }
  }
  return totals
})

const regionalMax = computed(() => Math.max(...Object.values(regionalTotals.value)))
</script>

<template>
  <v-app-bar flat color="surface" elevation="0" class="border-b">
    <v-app-bar-title class="text-h6 font-weight-bold">
      <v-icon icon="mdi-truck-fast" class="mr-2" />
      FastForward Logistics Dashboard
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
          <MetricCard label="Revenue" :value="formatCurrency(totalRevenue)" :change="revenueChange" />
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <MetricCard label="Visitors" :value="formatNumber(totalVisitors)" :change="visitorsChange" />
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <MetricCard label="Conversions" :value="`${avgConversions.toFixed(1)}%`" :change="conversionsChange" />
        </v-col>

        <v-col cols="12" sm="6" lg="3">
          <MetricCard label="Orders" :value="formatNumber(totalOrders)" :change="ordersChange" />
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
      <v-row class="mb-2">
        <v-col cols="12">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Conversion Rate Trend</div>
            <div style="height: 260px">
              <Line :data="conversionsChartData" :options="conversionsChartOptions" />
            </div>
          </v-card>
        </v-col>
      </v-row>

      <!-- Shipment Volume / On-Time Delivery / Open Exceptions -->
      <v-row class="mb-2">
        <v-col cols="12" md="4">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Shipment Volume</div>
            <div style="height: 260px">
              <Line :data="shipmentChartData" :options="shipmentChartOptions" />
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" md="4">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">On-Time Delivery Rate</div>
            <div style="height: 260px">
              <Bar :data="deliveryChartData" :options="deliveryChartOptions" />
            </div>
          </v-card>
        </v-col>

        <v-col cols="12" md="4">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Open Exceptions</div>
            <div style="height: 260px">
              <Line :data="exceptionsChartData" :options="exceptionsChartOptions" />
            </div>
          </v-card>
        </v-col>
      </v-row>

      <!-- Regional Performance -->
      <v-row>
        <v-col cols="12">
          <v-card variant="tonal" rounded="lg" class="pa-4">
            <div class="text-subtitle-2 text-medium-emphasis mb-3">Regional Performance</div>
            <v-row>
              <v-col
                v-for="region in regions"
                :key="region"
                cols="12"
                sm="6"
                md="3"
              >
                <div class="text-center">
                  <v-icon
                    icon="mdi-map-marker"
                    :color="regionColors[region]"
                    size="32"
                    class="mb-1"
                  />
                  <div class="text-caption text-medium-emphasis">{{ regionLabels[region] }}</div>
                  <div class="text-h6 font-weight-bold">{{ formatNumber(regionalTotals[region]) }}</div>
                  <v-progress-linear
                    :model-value="regionalMax > 0 ? (regionalTotals[region] / regionalMax) * 100 : 0"
                    :color="regionColors[region]"
                    rounded
                    height="6"
                    class="mt-2"
                  />
                </div>
              </v-col>
            </v-row>
          </v-card>
        </v-col>
      </v-row>
    </v-container>
  </v-main>
</template>
