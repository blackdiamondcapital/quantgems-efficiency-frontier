<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { MAIN_SITE_URL } from '../lib/siteLinks'
import { computeFrontier, searchSymbols } from '../services/api'

const PRESETS = {
  mega: {
    label: '權值股',
    symbols: ['2330', '2317', '2454', '2412', '2308', '2881', '2882', '1301'],
  },
  semi: {
    label: '半導體',
    symbols: ['2330', '2454', '2303', '3711', '3034', '2379', '2408', '3443'],
  },
  finance: {
    label: '金融',
    symbols: ['2881', '2882', '2891', '2886', '2884', '2885', '2880', '2892'],
  },
}

const STORAGE_KEY = 'qg_frontier_universe'
const CAPITAL_STORAGE_KEY = 'qg_frontier_capital'

const symbols = ref([...PRESETS.mega.symbols])
const lookback = ref(504)
const rfPct = ref(1.5)
const longOnly = ref(true)
const investmentCapital = ref(1000000)
const query = ref('')
const suggestions = ref([])
const loading = ref(false)
const error = ref('')
const result = ref(null)
const selectedKey = ref('tangency')
const selectedIndex = ref(-1)
const hoveredPoint = ref(null)

const activePresetKey = computed(() => Object.entries(PRESETS).find(([, item]) => (
  item.symbols.length === symbols.value.length
  && item.symbols.every((symbol) => symbols.value.includes(symbol))
))?.[0] || '')

const selected = computed(() => {
  if (!result.value) return null
  if (selectedKey.value === 'gmv') return { key: 'gmv', title: '全球最小變異數', ...result.value.gmv }
  if (selectedKey.value === 'point' && result.value.frontier[selectedIndex.value]) {
    return { key: 'point', title: '前緣上的組合', ...result.value.frontier[selectedIndex.value] }
  }
  return { key: 'tangency', title: '最大夏普（切線組合）', ...result.value.tangency }
})

const weightRows = computed(() => {
  if (!selected.value) return []
  return Object.entries(selected.value.weights)
    .map(([symbol, weight]) => ({
      symbol,
      name: result.value?.assets.find((a) => a.symbol === symbol)?.name || symbol,
      weight,
      amount: weight * Math.max(0, Number(investmentCapital.value) || 0),
    }))
    .filter((row) => Math.abs(row.weight) >= 0.0005)
    .sort((a, b) => b.weight - a.weight)
})

const comparisonRows = computed(() => {
  if (!result.value) return []
  return [
    { key: 'tangency', label: '最大夏普', ...result.value.tangency },
    { key: 'gmv', label: '最小變異數', ...result.value.gmv },
  ]
})

const portfolioSummary = computed(() => {
  const rows = weightRows.value.filter((row) => row.weight > 0.0005)
  if (!rows.length) return null
  const topWeight = rows[0].weight
  const top3Weight = rows.slice(0, 3).reduce((sum, row) => sum + row.weight, 0)
  const effectiveHoldings = 1 / rows.reduce((sum, row) => sum + row.weight ** 2, 0)
  const level = top3Weight >= 0.8 ? '集中' : top3Weight >= 0.6 ? '中度集中' : '分散'
  return { holdings: rows.length, topWeight, top3Weight, effectiveHoldings, level }
})

const chart = computed(() => {
  const data = result.value
  if (!data) return null
  const pts = [
    ...data.assets.map((a) => ({ vol: a.vol, ret: a.ret })),
    ...data.frontier,
    data.gmv,
    data.tangency,
    { vol: 0, ret: data.rf },
  ]
  const maxVol = Math.max(...pts.map((p) => p.vol), 0.08)
  const minRet = Math.min(...pts.map((p) => p.ret), data.rf, 0)
  const maxRet = Math.max(...pts.map((p) => p.ret), data.rf, 0.08)
  const padX = maxVol * 0.08
  const padY = (maxRet - minRet) * 0.12 || 0.02
  const x0 = 56
  const y0 = 28
  const w = 560
  const h = 292
  const x = (vol) => x0 + ((vol) / (maxVol + padX)) * w
  const y = (ret) => y0 + h - ((ret - (minRet - padY)) / ((maxRet + padY) - (minRet - padY))) * h
  const path = data.frontier.map((p, i) => `${i ? 'L' : 'M'}${x(p.vol).toFixed(1)},${y(p.ret).toFixed(1)}`).join(' ')
  const cal = `M${x(0).toFixed(1)},${y(data.rf).toFixed(1)} L${x(data.tangency.vol).toFixed(1)},${y(data.tangency.ret).toFixed(1)}`
  const xTicks = Array.from({ length: 5 }, (_, i) => {
    const value = (maxVol * i) / 4
    return { value, pos: x(value) }
  })
  const yTicks = Array.from({ length: 5 }, (_, i) => {
    const value = minRet + ((maxRet - minRet) * i) / 4
    return { value, pos: y(value) }
  })
  return { x, y, path, cal, maxVol, minRet, maxRet, xTicks, yTicks }
})

function pct(v, digits = 1) {
  if (v == null || !Number.isFinite(Number(v))) return '—'
  return `${(Number(v) * 100).toFixed(digits)}%`
}

function sharpe(v) {
  if (v == null || !Number.isFinite(Number(v))) return '—'
  return Number(v).toFixed(2)
}

function displaySymbol(symbol) {
  return String(symbol || '').replace(/\.(TW|TWO)$/i, '')
}

function currency(value) {
  if (!Number.isFinite(Number(value))) return '—'
  return new Intl.NumberFormat('zh-TW', {
    style: 'currency',
    currency: 'TWD',
    maximumFractionDigits: 0,
  }).format(Number(value))
}

function openChart(symbol) {
  window.open(`${MAIN_SITE_URL}/?symbol=${encodeURIComponent(symbol)}`, '_blank', 'noopener,noreferrer')
}

function applyPreset(key) {
  symbols.value = [...PRESETS[key].symbols]
}

function removeSymbol(sym) {
  symbols.value = symbols.value.filter((s) => s !== sym)
}

function addSymbol(item) {
  const next = String(item.symbol || '').toUpperCase()
  if (!next || symbols.value.includes(next) || symbols.value.length >= 16) return
  symbols.value = [...symbols.value, next]
  query.value = ''
  suggestions.value = []
}

async function onSearch() {
  const q = query.value.trim()
  if (!q) {
    suggestions.value = []
    return
  }
  try {
    const json = await searchSymbols(q)
    suggestions.value = json.data || []
  } catch {
    suggestions.value = []
  }
}

let searchTimer = 0
watch(query, () => {
  window.clearTimeout(searchTimer)
  searchTimer = window.setTimeout(onSearch, 180)
})

watch(investmentCapital, (value) => {
  try { localStorage.setItem(CAPITAL_STORAGE_KEY, String(Math.max(0, Number(value) || 0))) } catch {}
})

async function run() {
  loading.value = true
  error.value = ''
  try {
    const json = await computeFrontier({
      symbols: symbols.value,
      lookback: lookback.value,
      rf: Number(rfPct.value) / 100,
      longOnly: longOnly.value,
    })
    result.value = json.data
    selectedKey.value = 'tangency'
    selectedIndex.value = -1
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(symbols.value)) } catch {}
  } catch (e) {
    error.value = e.message || '計算失敗'
  } finally {
    loading.value = false
  }
}

function pickFrontier(idx) {
  selectedKey.value = 'point'
  selectedIndex.value = idx
}

onMounted(() => {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]')
    if (Array.isArray(saved) && saved.length >= 2) symbols.value = saved.map(String)
    const savedCapital = Number(localStorage.getItem(CAPITAL_STORAGE_KEY))
    if (Number.isFinite(savedCapital) && savedCapital > 0) investmentCapital.value = savedCapital
  } catch {}
  run()
})
</script>

<template>
  <section class="workbench">
    <div class="hero">
      <div>
        <p class="kicker">EFFICIENT FRONTIER</p>
        <h2>從風險與報酬出發，<span>找到適合你的投資組合。</span></h2>
        <p class="lead">
          以歷史報酬與共變異數估計投資組合，互動比較最大夏普、最小變異數與效率前緣上的每一個解。
        </p>
      </div>
      <div class="hero-badges" aria-label="模型特點">
        <span>台股資料</span><span>年化估計</span><span>即時計算</span>
      </div>
    </div>

    <form class="panel controls" @submit.prevent="run">
      <div class="control-head">
        <div><span class="step">01</span><b>建立投資範圍</b></div>
        <span>{{ symbols.length }} / 16 檔</span>
      </div>
      <div class="presets">
        <button v-for="(item, key) in PRESETS" :key="key" type="button" class="chip" :class="{ active: activePresetKey === key }" @click="applyPreset(key)">
          {{ item.label }}
        </button>
      </div>
      <div class="universe">
        <button v-for="sym in symbols" :key="sym" type="button" class="tag" @click="removeSymbol(sym)">
          {{ displaySymbol(sym) }} <span aria-hidden="true">×</span>
        </button>
        <div class="search-box">
          <input v-model="query" placeholder="加入代號或名稱" autocomplete="off" />
          <ul v-if="suggestions.length" class="suggest">
            <li v-for="item in suggestions" :key="item.symbol">
              <button type="button" @click="addSymbol(item)">{{ displaySymbol(item.symbol) }}　{{ item.name }}</button>
            </li>
          </ul>
        </div>
      </div>
      <div class="control-head model-head">
        <div><span class="step">02</span><b>設定模型參數</b></div>
      </div>
      <div class="opts">
        <label>
          回顧期
          <select v-model.number="lookback">
            <option :value="252">約 1 年（252 日）</option>
            <option :value="504">約 2 年（504 日）</option>
            <option :value="756">約 3 年（756 日）</option>
          </select>
        </label>
        <label>
          無風險利率
          <span class="rf">
            <input v-model.number="rfPct" type="number" min="0" max="10" step="0.1" />
            <em>%</em>
          </span>
        </label>
        <label class="capital-field">
          投資資金
          <span class="money-input">
            <em>NT$</em>
            <input v-model.number="investmentCapital" type="number" min="1000" step="10000" inputmode="numeric" />
          </span>
        </label>
        <label class="check">
          <input v-model="longOnly" type="checkbox" />
          不可放空（權重 ≥ 0）
        </label>
        <button class="btn" type="submit" :disabled="loading || symbols.length < 2">
          {{ loading ? '估計中…' : '估計效率前緣' }}
        </button>
      </div>
      <p v-if="error" class="err">{{ error }}</p>
    </form>

    <section v-if="result" class="overview" aria-label="模型結果摘要">
      <div class="overview-head">
        <div><span class="step">03</span><b>比較最佳化結果</b></div>
        <span v-if="result.startDate">{{ result.startDate }} — {{ result.endDate }} · {{ result.observations }} 個共同交易日</span>
      </div>
      <div class="comparison-grid">
        <button v-for="row in comparisonRows" :key="row.key" type="button" class="comparison-card" :class="{ active: selectedKey === row.key }" @click="selectedKey = row.key">
          <span class="comparison-label">{{ row.label }}</span>
          <strong>{{ pct(row.ret) }}</strong>
          <span>年化報酬</span>
          <dl><div><dt>波動</dt><dd>{{ pct(row.vol) }}</dd></div><div><dt>夏普</dt><dd>{{ sharpe(row.sharpe) }}</dd></div></dl>
        </button>
        <div v-if="portfolioSummary" class="insight-card">
          <span class="comparison-label">目前組合觀察</span>
          <strong>{{ portfolioSummary.level }}</strong>
          <p>前 3 大持股占 {{ pct(portfolioSummary.top3Weight) }}，有效持股約 {{ portfolioSummary.effectiveHoldings.toFixed(1) }} 檔。</p>
        </div>
      </div>
    </section>

    <div v-if="result && chart" class="stage">
      <figure class="chart-card">
        <div class="card-head"><div><span>RISK / RETURN MAP</span><h3>效率前緣</h3></div><span>點擊前緣選擇配置</span></div>
        <svg viewBox="0 0 640 360" role="img" aria-label="效率前緣圖：橫軸風險、縱軸期望報酬">
          <text x="320" y="18" text-anchor="middle" class="chart-title">效率前緣（年化）</text>
          <g v-for="tick in chart.xTicks" :key="`x-${tick.value}`">
            <line :x1="tick.pos" y1="28" :x2="tick.pos" y2="320" class="grid-line" />
            <text :x="tick.pos" y="337" text-anchor="middle" class="tick-label">{{ pct(tick.value, 0) }}</text>
          </g>
          <g v-for="tick in chart.yTicks" :key="`y-${tick.value}`">
            <line x1="56" :y1="tick.pos" x2="616" :y2="tick.pos" class="grid-line" />
            <text x="49" :y="tick.pos + 4" text-anchor="end" class="tick-label">{{ pct(tick.value, 0) }}</text>
          </g>
          <line x1="56" y1="320" x2="616" y2="320" class="axis" />
          <line x1="56" y1="28" x2="56" y2="320" class="axis" />
          <text x="336" y="354" text-anchor="middle" class="axis-label">年化標準差</text>
          <text x="12" y="180" transform="rotate(-90 12 180)" text-anchor="middle" class="axis-label">年化平均報酬</text>
          <path :d="chart.cal" class="cal" />
          <path :d="chart.path" class="frontier" />
          <circle
            v-for="(a, i) in result.assets"
            :key="'a'+i"
            :cx="chart.x(a.vol)"
            :cy="chart.y(a.ret)"
            r="5"
            class="asset"
            tabindex="0"
            @mouseenter="hoveredPoint = { x: chart.x(a.vol), y: chart.y(a.ret), label: `${displaySymbol(a.symbol)} ${a.name}`, ret: a.ret, vol: a.vol }"
            @mouseleave="hoveredPoint = null"
            @focus="hoveredPoint = { x: chart.x(a.vol), y: chart.y(a.ret), label: `${displaySymbol(a.symbol)} ${a.name}`, ret: a.ret, vol: a.vol }"
            @blur="hoveredPoint = null"
          >
            <title>{{ displaySymbol(a.symbol) }} {{ a.name }}</title>
          </circle>
          <circle
            v-for="(p, i) in result.frontier"
            :key="'f'+i"
            :cx="chart.x(p.vol)"
            :cy="chart.y(p.ret)"
            r="5"
            class="fdot"
            :class="{ active: selectedKey === 'point' && selectedIndex === i }"
            @click="pickFrontier(i)"
            @mouseenter="hoveredPoint = { x: chart.x(p.vol), y: chart.y(p.ret), label: `前緣組合 ${i + 1}`, ret: p.ret, vol: p.vol }"
            @mouseleave="hoveredPoint = null"
          />
          <circle :cx="chart.x(result.gmv.vol)" :cy="chart.y(result.gmv.ret)" r="8" class="gmv" @click="selectedKey = 'gmv'" @mouseenter="hoveredPoint = { x: chart.x(result.gmv.vol), y: chart.y(result.gmv.ret), label: '全球最小變異數', ret: result.gmv.ret, vol: result.gmv.vol }" @mouseleave="hoveredPoint = null" />
          <circle :cx="chart.x(result.tangency.vol)" :cy="chart.y(result.tangency.ret)" r="8" class="tan" @click="selectedKey = 'tangency'" @mouseenter="hoveredPoint = { x: chart.x(result.tangency.vol), y: chart.y(result.tangency.ret), label: '最大夏普組合', ret: result.tangency.ret, vol: result.tangency.vol }" @mouseleave="hoveredPoint = null" />
          <g v-if="hoveredPoint" class="chart-tooltip" pointer-events="none">
            <rect :x="Math.min(hoveredPoint.x + 10, 430)" :y="Math.max(hoveredPoint.y - 58, 30)" width="190" height="52" rx="8" />
            <text :x="Math.min(hoveredPoint.x + 20, 440)" :y="Math.max(hoveredPoint.y - 36, 52)" class="tooltip-title">{{ hoveredPoint.label }}</text>
            <text :x="Math.min(hoveredPoint.x + 20, 440)" :y="Math.max(hoveredPoint.y - 17, 71)" class="tooltip-value">報酬 {{ pct(hoveredPoint.ret) }} · 波動 {{ pct(hoveredPoint.vol) }}</text>
          </g>
        </svg>
        <figcaption>
          灰金點＝個股；金線＝效率前緣；薄荷點＝最小變異數；金點＝最大夏普。虛線為資本配置線（CAL）。
          <span v-if="result.startDate">樣本 {{ result.startDate }}～{{ result.endDate }}，共同交易日 {{ result.observations }}。</span>
        </figcaption>
      </figure>

      <aside class="result-card">
        <div class="tabs">
          <button type="button" :class="{ active: selectedKey === 'tangency' }" @click="selectedKey = 'tangency'">最大夏普</button>
          <button type="button" :class="{ active: selectedKey === 'gmv' }" @click="selectedKey = 'gmv'">最小變異數</button>
        </div>
        <p class="pick-title">{{ selected?.title }}</p>
        <dl class="stats">
          <div><dt>期望報酬</dt><dd>{{ pct(selected?.ret) }}</dd></div>
          <div><dt>波動</dt><dd>{{ pct(selected?.vol) }}</dd></div>
          <div><dt>夏普</dt><dd>{{ sharpe(selected?.sharpe) }}</dd></div>
        </dl>
        <div class="allocation-head">
          <span>資金配置</span>
          <strong>{{ currency(investmentCapital) }}</strong>
        </div>
        <ul class="weights">
          <li v-for="row in weightRows" :key="row.symbol">
            <button type="button" class="sym" @click="openChart(row.symbol)">
              <b>{{ displaySymbol(row.symbol) }}</b>
              <small>{{ row.name }}</small>
            </button>
            <i :style="{ width: `${Math.max(2, Math.abs(row.weight) * 100)}%` }" />
            <span class="allocation-value">
              <b>{{ (row.weight * 100).toFixed(1) }}%</b>
              <small>{{ currency(row.amount) }}</small>
            </span>
          </li>
        </ul>
      </aside>
    </div>

    <div v-if="result" class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>標的</th>
            <th>平均數</th>
            <th>標準差</th>
            <th>夏普</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="a in result.assets" :key="a.symbol">
            <td>
              <button type="button" class="sym" @click="openChart(a.symbol)">
                <b>{{ displaySymbol(a.symbol) }}</b>
                <small>{{ a.name }}</small>
              </button>
            </td>
            <td>{{ pct(a.ret) }}</td>
            <td>{{ pct(a.vol) }}</td>
            <td>{{ sharpe(a.sharpe) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>
</template>

<style scoped>
.workbench { display: grid; gap: 22px; }
.hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: end;
  gap: 24px;
  padding: 18px 4px 10px;
}
.hero h2 {
  margin: 0 0 10px;
  max-width: none;
  font-size: clamp(1.5rem, 2.8vw, 2.15rem);
  line-height: 1.25;
  letter-spacing: 0.02em;
  color: #f7edd4;
  white-space: nowrap;
}
.hero h2 span {
  color: transparent;
  background: linear-gradient(90deg, #f3e0b0, #c8963e);
  -webkit-background-clip: text;
  background-clip: text;
}
.hero-badges { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: 7px; }
.hero-badges span {
  padding: 7px 11px;
  border: 1px solid rgba(212, 175, 110, 0.28);
  border-radius: 999px;
  background: linear-gradient(165deg, rgba(212, 175, 110, 0.12), rgba(8, 15, 28, 0.55));
  color: rgba(232, 201, 138, 0.88);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  white-space: nowrap;
}
.kicker {
  margin: 0 0 8px;
  color: transparent;
  background: linear-gradient(90deg, #f3e0b0, #c8963e);
  -webkit-background-clip: text;
  background-clip: text;
  letter-spacing: 0.22em;
  font-size: 10px;
  font-weight: 700;
}
.lead {
  margin: 0;
  color: rgba(232, 201, 138, 0.72);
  max-width: 46rem;
  font-size: clamp(0.9rem, 2vw, 1.02rem);
  line-height: 1.75;
}

.panel, .overview {
  position: relative;
  padding: 18px;
  border-radius: 18px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  background: linear-gradient(180deg, rgba(30, 41, 59, 0.55) 0%, rgba(8, 15, 30, 0.96) 42%);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.08);
  overflow: hidden;
}
.panel::before, .overview::before {
  content: "";
  position: absolute;
  left: 18px;
  right: 18px;
  top: 0;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, transparent, #e8c98a, transparent);
  opacity: 0.55;
}
.control-head, .overview-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
  color: rgba(232, 201, 138, 0.55);
  font-size: 0.78rem;
}
.control-head > div, .overview-head > div {
  display: flex;
  align-items: center;
  gap: 9px;
  color: #f4e6c4;
  font-size: 0.92rem;
}
.step {
  display: inline-grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  border: 1px solid rgba(212, 175, 110, 0.32);
  background: rgba(212, 175, 110, 0.12);
  color: #f0dfb8;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.04em;
}
.model-head {
  margin-top: 18px;
  padding-top: 16px;
  border-top: 1px solid rgba(212, 175, 110, 0.14);
}
.presets, .universe, .opts { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
.universe { margin: 10px 0; }
.chip, .tag, .btn, .tabs button, .sym {
  min-height: 40px;
  border-radius: 999px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  background: transparent;
  color: inherit;
  cursor: pointer;
}
.chip, .tag { padding: 0 12px; transition: border-color 0.2s ease, background 0.2s ease, transform 0.2s ease; }
.chip:hover, .tag:hover {
  transform: translateY(-1px);
  border-color: rgba(212, 175, 110, 0.5);
}
.chip.active {
  background: linear-gradient(180deg, rgba(212, 175, 110, 0.22), rgba(212, 175, 110, 0.1));
  border-color: rgba(212, 175, 110, 0.48);
  color: #f7edd4;
  box-shadow: inset 0 1px 0 rgba(255, 248, 230, 0.14);
}
.tag {
  background: rgba(212, 175, 110, 0.08);
  border-color: rgba(212, 175, 110, 0.28);
  color: #f0dfb8;
}
.btn {
  padding: 0 18px;
  min-height: 44px;
  font-weight: 800;
  letter-spacing: 0.06em;
  background: linear-gradient(180deg, rgba(232, 201, 138, 0.92), rgba(201, 165, 106, 0.88));
  color: #1a1408;
  border-color: rgba(212, 175, 110, 0.55);
  box-shadow: 0 8px 22px rgba(0, 0, 0, 0.28), inset 0 1px 0 rgba(255, 248, 230, 0.35);
}
.btn:hover:not(:disabled) {
  transform: translateY(-1px);
  background: linear-gradient(180deg, #f0d9a8, #e8c98a);
}
.btn:disabled { opacity: 0.55; cursor: wait; }
.opts label { display: grid; gap: 4px; color: rgba(232, 201, 138, 0.72); font-size: 0.78rem; }
.opts select, .opts input[type="number"] {
  min-height: 40px;
  border-radius: 10px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  background: rgba(8, 15, 28, 0.82);
  color: #f4e6c4;
  padding: 0 10px;
}
.rf { display: flex; align-items: center; gap: 6px; }
.rf em { font-style: normal; color: rgba(232, 201, 138, 0.78); }
.capital-field { min-width: 180px; }
.money-input {
  display: flex;
  align-items: center;
  min-height: 40px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  border-radius: 10px;
  background: rgba(8, 15, 28, 0.82);
  overflow: hidden;
}
.money-input em {
  padding-left: 10px;
  color: #c9a56a;
  font-size: 0.72rem;
  font-style: normal;
  font-weight: 800;
  letter-spacing: 0.04em;
}
.money-input input[type="number"] { width: 125px; min-width: 0; border: 0; background: transparent; color: #f4e6c4; }
.check { display: flex !important; align-items: center; gap: 8px; min-height: 40px; }
.search-box { position: relative; flex: 1 1 180px; }
.search-box input {
  width: 100%;
  min-height: 40px;
  border-radius: 999px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  background: rgba(8, 15, 28, 0.82);
  color: #f4e6c4;
  padding: 0 12px;
}
.suggest {
  position: absolute;
  z-index: 8;
  left: 0;
  right: 0;
  top: calc(100% + 4px);
  margin: 0;
  padding: 6px;
  list-style: none;
  border-radius: 12px;
  background: rgba(8, 15, 28, 0.98);
  border: 1px solid rgba(212, 175, 110, 0.22);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.35);
}
.suggest button {
  width: 100%;
  text-align: left;
  border: 0;
  background: none;
  color: inherit;
  min-height: 40px;
  cursor: pointer;
  border-radius: 8px;
}
.suggest button:hover { background: rgba(212, 175, 110, 0.1); }
.err {
  margin: 12px 0 0;
  padding: 10px 12px;
  border: 1px solid rgba(212, 175, 110, 0.28);
  border-radius: 10px;
  background: rgba(212, 175, 110, 0.08);
  color: #f0dfb8;
}

.overview-head { margin-bottom: 14px; }
.comparison-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)) minmax(210px, 0.85fr); gap: 10px; }
.comparison-card, .insight-card {
  position: relative;
  min-width: 0;
  padding: 15px;
  border: 1px solid rgba(212, 175, 110, 0.18);
  border-radius: 14px;
  background: linear-gradient(165deg, rgba(212, 175, 110, 0.1), rgba(8, 15, 28, 0.72));
  color: #f4e6c4;
  text-align: left;
  box-shadow: inset 0 1px 0 rgba(255, 248, 230, 0.1);
}
.comparison-card::after, .insight-card::after {
  content: "";
  position: absolute;
  left: 0;
  top: 12px;
  bottom: 12px;
  width: 2px;
  border-radius: 2px;
  background: linear-gradient(180deg, #e8c98a, rgba(212, 175, 110, 0.15));
}
.comparison-card { cursor: pointer; transition: border-color 0.2s ease, transform 0.2s ease, background 0.2s ease; }
.comparison-card:hover {
  transform: translateY(-2px);
  border-color: rgba(212, 175, 110, 0.42);
}
.comparison-card.active {
  border-color: rgba(212, 175, 110, 0.48);
  background: linear-gradient(145deg, rgba(212, 175, 110, 0.16), rgba(8, 15, 28, 0.78));
}
.comparison-label {
  display: block;
  color: #c9a56a;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.12em;
}
.comparison-card > strong, .insight-card > strong {
  display: block;
  margin-top: 8px;
  color: #f7edd4;
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-variant-numeric: tabular-nums;
}
.comparison-card > span:nth-child(3) { color: rgba(232, 201, 138, 0.55); font-size: 0.72rem; }
.comparison-card dl { display: flex; gap: 22px; margin: 14px 0 0; }
.comparison-card dl div { display: flex; gap: 6px; }
.comparison-card dt { color: rgba(232, 201, 138, 0.45); }
.comparison-card dd { margin: 0; font-weight: 800; color: #f4e6c4; }
.insight-card {
  background: linear-gradient(165deg, rgba(212, 175, 110, 0.14), rgba(8, 15, 28, 0.78));
}
.insight-card > strong { color: #e8c98a; }
.insight-card p {
  margin: 8px 0 0;
  color: rgba(232, 201, 138, 0.72);
  font-size: 0.8rem;
  line-height: 1.6;
}

.stage { display: grid; grid-template-columns: minmax(0, 1.45fr) minmax(280px, 0.7fr); gap: 14px; }
.chart-card, .result-card {
  margin: 0;
  border-radius: 18px;
  border: 1px solid rgba(212, 175, 110, 0.22);
  background: linear-gradient(180deg, rgba(30, 41, 59, 0.5) 0%, rgba(8, 15, 30, 0.96) 48%);
  box-shadow: 0 14px 36px rgba(0, 0, 0, 0.24), inset 0 1px 0 rgba(255, 255, 255, 0.06);
  padding: 15px 16px 16px;
}
.card-head { display: flex; justify-content: space-between; align-items: end; gap: 12px; padding: 2px 4px 8px; }
.card-head span { color: rgba(232, 201, 138, 0.45); font-size: 0.67rem; letter-spacing: 0.14em; }
.card-head h3 { margin: 2px 0 0; font-size: 1.1rem; color: #f7edd4; letter-spacing: 0.04em; }
svg { width: 100%; height: auto; display: block; overflow: visible; }
.chart-title { fill: transparent; font-size: 1px; }
.grid-line { stroke: rgba(212, 175, 110, 0.08); stroke-width: 1; }
.tick-label { fill: rgba(232, 201, 138, 0.45); font-size: 9px; }
.axis { stroke: rgba(212, 175, 110, 0.28); }
.axis-label { fill: rgba(232, 201, 138, 0.62); font-size: 10px; }
.frontier {
  fill: none;
  stroke: #e8c98a;
  stroke-width: 2.5;
  filter: drop-shadow(0 0 6px rgba(232, 201, 138, 0.28));
}
.cal { fill: none; stroke: rgba(232, 201, 138, 0.55); stroke-width: 1.4; stroke-dasharray: 5 5; }
.asset { fill: rgba(201, 165, 106, 0.45); cursor: help; transition: r 0.15s ease, fill 0.15s ease; }
.asset:hover, .asset:focus { fill: #f4e6c4; outline: none; }
.fdot { fill: rgba(232, 201, 138, 0.38); cursor: pointer; transition: r 0.15s ease, fill 0.15s ease; }
.fdot:hover, .fdot.active { fill: #f7edd4; }
.gmv { fill: #9ee0c3; stroke: #0c1f18; stroke-width: 2; cursor: pointer; }
.tan { fill: #e8c98a; stroke: #3a2a12; stroke-width: 2; cursor: pointer; }
.chart-tooltip rect {
  fill: rgba(8, 15, 28, 0.96);
  stroke: rgba(212, 175, 110, 0.35);
}
.tooltip-title { fill: #f7edd4; font-size: 10px; font-weight: 800; }
.tooltip-value { fill: rgba(232, 201, 138, 0.72); font-size: 9px; }
figcaption {
  color: rgba(232, 201, 138, 0.62);
  font-size: 0.76rem;
  line-height: 1.55;
  margin-top: 8px;
  padding: 0 4px;
}

.tabs { display: flex; gap: 6px; flex-wrap: wrap; }
.tabs button { padding: 0 12px; color: rgba(232, 201, 138, 0.78); }
.tabs button.active {
  background: linear-gradient(180deg, rgba(232, 201, 138, 0.92), rgba(201, 165, 106, 0.88));
  color: #1a1408;
  border-color: rgba(212, 175, 110, 0.55);
  font-weight: 800;
}
.pick-title { margin: 12px 0 8px; font-weight: 800; color: #f7edd4; }
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 0 0 12px; }
.stats dt { color: #c9a56a; font-size: 0.72rem; letter-spacing: 0.08em; }
.stats dd {
  margin: 4px 0 0;
  font-weight: 800;
  color: #f4e6c4;
  font-variant-numeric: tabular-nums;
}
.allocation-head {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 10px;
  margin: 14px 0 12px;
  padding-top: 13px;
  border-top: 1px solid rgba(212, 175, 110, 0.14);
}
.allocation-head span { color: rgba(232, 201, 138, 0.62); font-size: 0.76rem; }
.allocation-head strong { color: #e8c98a; font-size: 0.92rem; font-variant-numeric: tabular-nums; }
.weights { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.weights li { display: grid; grid-template-columns: 5.2rem minmax(30px, 1fr) 6.8rem; gap: 8px; align-items: center; }
.weights i {
  display: block;
  height: 7px;
  border-radius: 99px;
  background: linear-gradient(90deg, rgba(201, 165, 106, 0.45), #e8c98a);
}
.allocation-value { display: flex; flex-direction: column; align-items: flex-end; line-height: 1.25; }
.allocation-value b { color: #f4e6c4; font-size: 0.9rem; font-variant-numeric: tabular-nums; }
.allocation-value small { color: rgba(232, 201, 138, 0.78); font-size: 0.68rem; white-space: nowrap; }
.sym {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 1px;
  border: 0;
  background: none;
  padding: 0;
  min-height: 0;
  color: #f4e6c4;
}
.sym small { color: rgba(232, 201, 138, 0.55); font-size: 0.72rem; }

.table-wrap {
  overflow-x: auto;
  border: 1px solid rgba(212, 175, 110, 0.18);
  border-radius: 14px;
  background: linear-gradient(180deg, rgba(30, 41, 59, 0.35), rgba(8, 15, 30, 0.85));
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.05);
}
table { width: 100%; border-collapse: collapse; min-width: 520px; }
th, td {
  padding: 11px 10px;
  text-align: right;
  border-bottom: 1px solid rgba(212, 175, 110, 0.1);
  font-variant-numeric: tabular-nums;
}
th:first-child, td:first-child { text-align: left; }
th { color: #c9a56a; font-size: 0.78rem; letter-spacing: 0.08em; }
td { color: #f4e6c4; }

@media (max-width: 1023px) {
  .stage { grid-template-columns: 1fr; }
  .comparison-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .insight-card { grid-column: 1 / -1; }
}
@media (max-width: 767px) {
  .workbench { gap: 14px; }
  .hero { grid-template-columns: 1fr; padding-top: 6px; }
  .hero h2 { font-size: clamp(1.45rem, 6.5vw, 1.9rem); white-space: normal; }
  .hero-badges { justify-content: flex-start; }
  .panel, .overview { padding: 14px; border-radius: 16px; }
  .opts { flex-direction: column; align-items: stretch; }
  .capital-field, .money-input { width: 100%; }
  .money-input input[type="number"] { width: 100%; }
  .btn { width: 100%; }
  .overview-head { align-items: flex-start; flex-direction: column; }
  .comparison-grid { grid-template-columns: 1fr; }
  .insight-card { grid-column: auto; }
  .comparison-card > strong, .insight-card > strong { font-size: 1.65rem; }
  .chart-card, .result-card { padding: 12px; border-radius: 16px; }
  .card-head > span { display: none; }
  .weights li { grid-template-columns: 5.5rem minmax(30px, 1fr) 6.6rem; }
}
</style>
