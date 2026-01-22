<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const domains = [
  'Quality/Originality of Idea',
  'Scientific Content',
  'Clinical Relevance of Content',
  'Quality of Presentation',
  'Slides',
  'Questions',
  'Effort'
]

const phase = ref('setup')
const numJudges = ref(3)
const numPresenters = ref(6)
const presenterNames = ref([])
const judgeNames = ref([])
const scores = ref({})
const results = ref([])
const showRandomise = ref(false)

function handleKeydown(e) {
  if ((e.altKey || e.ctrlKey) && e.key.toLowerCase() === 't') {
    e.preventDefault()
    showRandomise.value = !showRandomise.value
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

function startScoring() {
  presenterNames.value = Array.from({ length: numPresenters.value }, (_, i) => `Presenter ${i + 1}`)
  judgeNames.value = Array.from({ length: numJudges.value }, (_, i) => `Judge ${i + 1}`)
  scores.value = {}
  for (let j = 0; j < numJudges.value; j++) {
    scores.value[j] = {}
    for (let p = 0; p < numPresenters.value; p++) {
      scores.value[j][p] = {}
      for (const domain of domains) {
        scores.value[j][p][domain] = null
      }
    }
  }
  phase.value = 'scoring'
}

function calculateResults() {
  const presenterScores = []

  for (let p = 0; p < numPresenters.value; p++) {
    let totalScore = 0
    let scoreCount = 0
    const domainTotals = {}
    const domainCounts = {}

    for (const domain of domains) {
      domainTotals[domain] = 0
      domainCounts[domain] = 0
    }

    for (let j = 0; j < numJudges.value; j++) {
      for (const domain of domains) {
        const score = scores.value[j][p][domain]
        if (score !== null && score !== '') {
          const numScore = parseInt(score)
          totalScore += numScore
          scoreCount++
          domainTotals[domain] += numScore
          domainCounts[domain]++
        }
      }
    }

    const domainAverages = {}
    for (const domain of domains) {
      domainAverages[domain] = domainCounts[domain] > 0
        ? (domainTotals[domain] / domainCounts[domain]).toFixed(2)
        : 'N/A'
    }

    presenterScores.push({
      name: presenterNames.value[p],
      index: p,
      average: scoreCount > 0 ? (totalScore / scoreCount).toFixed(2) : 'N/A',
      total: totalScore,
      count: scoreCount,
      domainAverages
    })
  }

  presenterScores.sort((a, b) => {
    if (a.average === 'N/A') return 1
    if (b.average === 'N/A') return -1
    return parseFloat(b.average) - parseFloat(a.average)
  })

  results.value = presenterScores
  phase.value = 'results'
}

function backToScoring() {
  phase.value = 'scoring'
}

function reset() {
  phase.value = 'setup'
  scores.value = {}
  results.value = []
  presenterNames.value = []
  judgeNames.value = []
}

function downloadResults() {
  const lines = []
  const date = new Date().toLocaleDateString('en-GB', {
    day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit'
  })

  lines.push('Manchester Medical Society - Prize Presentation Results')
  lines.push(`Generated: ${date}`)
  lines.push('='.repeat(60))
  lines.push('')

  // Rankings summary
  lines.push('FINAL RANKINGS')
  lines.push('-'.repeat(40))
  results.value.forEach((result, index) => {
    lines.push(`${index + 1}. ${result.name} - Average: ${result.average} (Total: ${result.total})`)
  })
  lines.push('')

  // Domain averages per presenter
  lines.push('DOMAIN AVERAGES BY PRESENTER')
  lines.push('-'.repeat(40))
  results.value.forEach(result => {
    lines.push(`\n${result.name}:`)
    for (const domain of domains) {
      lines.push(`  ${domain}: ${result.domainAverages[domain]}`)
    }
  })
  lines.push('')

  // Raw per-judge scores
  lines.push('='.repeat(60))
  lines.push('RAW PER-JUDGE SCORES')
  lines.push('='.repeat(60))

  for (let j = 0; j < numJudges.value; j++) {
    lines.push(`\n${judgeNames.value[j]}`)
    lines.push('-'.repeat(40))

    for (let p = 0; p < numPresenters.value; p++) {
      lines.push(`  ${presenterNames.value[p]}:`)
      for (const domain of domains) {
        const score = scores.value[j][p][domain]
        const displayScore = score !== null && score !== '' ? score : '-'
        lines.push(`    ${domain}: ${displayScore}`)
      }
    }
  }

  const content = lines.join('\n')
  const blob = new Blob([content], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `mms-results-${new Date().toISOString().split('T')[0]}.txt`
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
  URL.revokeObjectURL(url)
}

function randomizeScores() {
  for (let j = 0; j < numJudges.value; j++) {
    for (let p = 0; p < numPresenters.value; p++) {
      for (const domain of domains) {
        scores.value[j][p][domain] = String(Math.floor(Math.random() * 4))
      }
    }
  }
}
</script>

<template>
  <div class="min-h-screen bg-gray-100 py-8 px-4">
    <div class="max-w-7xl mx-auto">
      <h1 class="text-3xl font-bold text-center text-gray-800 mb-2">
        Manchester Medical Society
      </h1>
      <h2 class="text-xl text-center text-gray-600 mb-4">
        Prize Presentation Scoring
      </h2>
      <div class="bg-amber-100 border border-amber-400 text-amber-800 px-4 py-2 rounded-md max-w-2xl mx-auto mb-8 text-center text-sm">
        <strong>Warning:</strong> No data is saved. Do not refresh the page or all scores will be lost.
      </div>

      <!-- Setup Phase -->
      <div v-if="phase === 'setup'" class="max-w-md mx-auto bg-white rounded-lg shadow-md p-6">
        <h3 class="text-lg font-semibold mb-4">Session Setup</h3>

        <div class="mb-4">
          <label class="block text-gray-700 mb-2">Number of Judges</label>
          <input
            type="number"
            v-model.number="numJudges"
            min="1"
            max="12"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div class="mb-6">
          <label class="block text-gray-700 mb-2">Number of Presenters</label>
          <input
            type="number"
            v-model.number="numPresenters"
            min="1"
            max="50"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <button
          @click="startScoring"
          class="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 transition-colors"
        >
          Start Scoring
        </button>

        <footer class="mt-6 pt-4 border-t border-gray-200 text-center text-sm text-gray-500">
          &copy; <a href="mailto:jp.lomas@gmail.com" class="underline decoration-dotted hover:decoration-solid active:decoration-solid hover:text-blue-600">JP Lomas</a> 2026
        </footer>
      </div>

      <!-- Scoring Phase -->
      <div v-if="phase === 'scoring'">
        <!-- Judge Names -->
        <div class="bg-white rounded-lg shadow-md p-6 mb-6">
          <h3 class="text-lg font-semibold mb-4">Judge Names</h3>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4">
            <div v-for="(name, index) in judgeNames" :key="'judge-name-' + index">
              <label class="block text-sm text-gray-600 mb-1">Judge {{ index + 1 }}</label>
              <input
                type="text"
                v-model="judgeNames[index]"
                class="w-full px-2 py-1 border border-gray-300 rounded text-sm focus:outline-none focus:ring-1 focus:ring-blue-500"
              />
            </div>
          </div>
        </div>

        <!-- Presenter Names -->
        <div class="bg-white rounded-lg shadow-md p-6 mb-6">
          <h3 class="text-lg font-semibold mb-4">Presenter Names</h3>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4">
            <div v-for="(name, index) in presenterNames" :key="'name-' + index">
              <label class="block text-sm text-gray-600 mb-1">Presenter {{ index + 1 }}</label>
              <input
                type="text"
                v-model="presenterNames[index]"
                class="w-full px-2 py-1 border border-gray-300 rounded text-sm focus:outline-none focus:ring-1 focus:ring-blue-500"
              />
            </div>
          </div>
        </div>

        <!-- Judge Tables -->
        <div v-for="j in numJudges" :key="'judge-' + j" class="bg-white rounded-lg shadow-md p-6 mb-6">
          <h3 class="text-lg font-semibold mb-4 text-blue-700">{{ judgeNames[j - 1] }}</h3>

          <!-- Desktop Table (xl screens and up) -->
          <div class="hidden xl:block overflow-x-auto">
            <table class="w-full text-sm">
              <thead>
                <tr class="bg-gray-50">
                  <th class="px-3 py-2 text-left font-medium text-gray-700">Presenter</th>
                  <th v-for="domain in domains" :key="domain" class="px-2 py-2 text-center font-medium text-gray-700 whitespace-nowrap">
                    {{ domain }}
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in numPresenters" :key="'p-' + p" class="border-t border-gray-200">
                  <td class="px-3 py-2 font-medium text-gray-800">{{ presenterNames[p - 1] }}</td>
                  <td v-for="domain in domains" :key="domain" class="px-2 py-2 text-center">
                    <select
                      v-model="scores[j - 1][p - 1][domain]"
                      class="w-14 px-1 py-1 border border-gray-300 rounded text-center focus:outline-none focus:ring-1 focus:ring-blue-500"
                    >
                      <option :value="null">-</option>
                      <option value="0">0</option>
                      <option value="1">1</option>
                      <option value="2">2</option>
                      <option value="3">3</option>
                    </select>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Mobile/Tablet Cards (below xl) -->
          <div class="xl:hidden space-y-4">
            <div v-for="p in numPresenters" :key="'card-' + p" class="border border-gray-200 rounded-lg p-4">
              <h4 class="font-semibold text-gray-800 mb-3 pb-2 border-b">{{ presenterNames[p - 1] }}</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-x-8 sm:gap-y-3">
                <div v-for="domain in domains" :key="domain" class="flex items-center justify-between gap-2">
                  <span class="text-sm text-gray-600">{{ domain }}</span>
                  <select
                    v-model="scores[j - 1][p - 1][domain]"
                    class="w-16 px-2 py-1 border border-gray-300 rounded text-center focus:outline-none focus:ring-1 focus:ring-blue-500"
                  >
                    <option :value="null">-</option>
                    <option value="0">0</option>
                    <option value="1">1</option>
                    <option value="2">2</option>
                    <option value="3">3</option>
                  </select>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="flex gap-4 justify-center">
          <button
            @click="reset"
            class="bg-gray-500 text-white py-2 px-6 rounded-md hover:bg-gray-600 transition-colors"
          >
            Reset
          </button>
          <button
            v-show="showRandomise"
            @click="randomizeScores"
            class="bg-purple-600 text-white py-2 px-6 rounded-md hover:bg-purple-700 transition-colors"
          >
            Randomise
          </button>
          <button
            @click="calculateResults"
            class="bg-green-600 text-white py-2 px-6 rounded-md hover:bg-green-700 transition-colors"
          >
            Calculate Results
          </button>
        </div>
      </div>

      <!-- Results Phase -->
      <div v-if="phase === 'results'" class="bg-white rounded-lg shadow-md p-6">
        <h3 class="text-xl font-semibold mb-6 text-center">Results - Ranked by Average Score</h3>

        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="bg-gray-50">
                <th class="px-3 py-2 text-center font-medium text-gray-700">Rank</th>
                <th class="px-3 py-2 text-left font-medium text-gray-700">Presenter</th>
                <th class="px-3 py-2 text-center font-medium text-gray-700 bg-green-100">Average</th>
                <th class="px-3 py-2 text-center font-medium text-gray-700 bg-blue-100">Total</th>
                <th v-for="domain in domains" :key="domain" class="px-2 py-2 text-center font-medium text-gray-700 whitespace-nowrap">
                  {{ domain }}
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in results" :key="result.index"
                  :class="{'bg-yellow-50': index === 0, 'bg-gray-50': index === 1, 'bg-orange-50': index === 2}"
                  class="border-t border-gray-200">
                <td class="px-3 py-3 text-center font-bold" :class="{'text-yellow-600': index === 0, 'text-gray-500': index === 1, 'text-orange-600': index === 2}">
                  {{ index + 1 }}
                </td>
                <td class="px-3 py-3 font-medium text-gray-800">{{ result.name }}</td>
                <td class="px-3 py-3 text-center font-bold text-green-700 bg-green-100">{{ result.average }}</td>
                <td class="px-3 py-3 text-center font-bold text-blue-700 bg-blue-100">{{ result.total }}</td>
                <td v-for="domain in domains" :key="domain" class="px-2 py-3 text-center text-gray-600">
                  {{ result.domainAverages[domain] }}
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mt-6 text-center text-gray-500 text-sm">
          Scores are averaged across all judges (0-3 scale per domain)
        </div>

        <div class="flex gap-4 justify-center mt-6">
          <button
            @click="backToScoring"
            class="bg-blue-600 text-white py-2 px-6 rounded-md hover:bg-blue-700 transition-colors"
          >
            Back to Scoring
          </button>
          <button
            @click="downloadResults"
            class="bg-emerald-600 text-white py-2 px-6 rounded-md hover:bg-emerald-700 transition-colors"
          >
            Download Results
          </button>
          <button
            @click="reset"
            class="bg-gray-500 text-white py-2 px-6 rounded-md hover:bg-gray-600 transition-colors"
          >
            New Session
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
