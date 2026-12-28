<template>
    <section v-if="canView" class="insights-card">
        <div class="insights-header">
            <div>
                <h2 class="insights-title">
                    <i class="fas fa-chart-simple"></i>
                    <span>วิเคราะห์การขาย</span>
                </h2>
                <p class="insights-subtitle">สินค้าขายดี ลูกค้าซื้อสูงสุด ของที่ควรเติม และยอดตามรถ</p>
            </div>
            <button v-if="!isOpen" type="button" class="open-btn" @click="open">
                <i class="fas fa-magnifying-glass-chart"></i>
                <span>ดูข้อมูลวิเคราะห์</span>
            </button>
            <div v-else class="header-actions">
                <span v-if="current" class="loaded-at">ข้อมูลเมื่อ {{ current.loadedAt }}</span>
                <button type="button" class="ghost-btn" :disabled="loading || !range" @click="load(true)">
                    <i class="fas fa-rotate-right" :class="{ 'fa-spin': loading }"></i>
                    <span>รีเฟรช</span>
                </button>
                <button type="button" class="ghost-btn" @click="isOpen = false">ซ่อน</button>
            </div>
        </div>

        <div v-if="isOpen" class="insights-body">
            <div class="period-row">
                <button v-for="p in PERIODS" :key="p.key" type="button" class="chip" :class="{ active: period === p.key }"
                    :aria-pressed="period === p.key" @click="selectPeriod(p.key)">{{ p.label }}</button>
                <form v-if="period === 'custom'" class="custom-range" @submit.prevent="load()">
                    <input type="date" v-model="customStart" :max="customEnd" aria-label="ตั้งแต่วันที่" required />
                    <span>ถึง</span>
                    <input type="date" v-model="customEnd" :min="customStart" aria-label="ถึงวันที่" required />
                    <button type="submit" class="ghost-btn" :disabled="loading">ดูข้อมูล</button>
                </form>
            </div>

            <div class="tab-row">
                <div class="tabs" role="tablist">
                    <button v-for="t in TABS" :key="t.key" type="button" role="tab" class="tab" :class="{ active: tab === t.key }"
                        :aria-selected="tab === t.key" @click="tab = t.key">{{ t.label }}</button>
                </div>
                <div v-if="activeTab.sorts" class="sort-toggle">
                    <button v-for="s in activeTab.sorts" :key="s.key" type="button" :class="{ active: sort === s.key }"
                        :aria-pressed="sort === s.key" @click="sort = s.key">{{ s.label }}</button>
                </div>
            </div>

            <p class="tab-note">{{ activeTab.note }}</p>

            <div v-if="error" class="state error" role="alert">
                <p>{{ error }}</p>
                <button type="button" class="ghost-btn" @click="load(true)">ลองใหม่</button>
            </div>
            <div v-else-if="loading" class="skeleton" aria-label="กำลังโหลดข้อมูล">
                <div v-for="n in 5" :key="n"></div>
            </div>
            <div v-else-if="!current" class="state">เลือกช่วงวันที่ แล้วกด "ดูข้อมูล"</div>
            <div v-else-if="rows.length === 0" class="state">{{ activeTab.empty }}</div>
            <ol v-else class="rank-list">
                <li v-for="(row, index) in rows" :key="row.id" class="rank-row">
                    <span class="rank" :class="{ top: index < 3 && tab !== 'restock' }">{{ index + 1 }}</span>
                    <div class="rank-main">
                        <div class="rank-name" :title="row.name">
                            {{ row.name }} <small v-if="row.code">{{ row.code }}</small>
                        </div>
                        <div v-if="row.percent !== undefined" class="bar"><div :style="{ width: row.percent + '%' }"></div></div>
                        <div v-else class="restock-detail">{{ row.detail }}</div>
                    </div>
                    <div class="rank-values">
                        <strong :class="{ urgent: row.urgent }">{{ row.primary }}</strong>
                        <span>{{ row.secondary }}</span>
                    </div>
                </li>
            </ol>
        </div>
    </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import axios from '@/lib/axios'
import { useUserStore } from '@/stores/user'

const PERIODS = [
    { key: 'month', label: 'เดือนนี้' },
    { key: 'lastMonth', label: 'เดือนก่อน' },
    { key: 'days30', label: '30 วันล่าสุด' },
    { key: 'custom', label: 'กำหนดเอง' },
]
const NET_NOTE = 'ยอดสุทธิหลังหักส่วนลดและสินค้าที่คืน จึงอาจไม่ตรงกับการ์ด "ยอดขายเดือนนี้" ซึ่งเป็นยอดก่อนหัก'
const TABS = [
    { key: 'products', label: 'สินค้าขายดี', note: NET_NOTE, empty: 'ไม่มียอดขายในช่วงนี้', sorts: [{ key: 'amount', label: 'ยอดเงิน' }, { key: 'count', label: 'จำนวนชิ้น' }] },
    { key: 'customers', label: 'ลูกค้าซื้อสูงสุด', note: NET_NOTE, empty: 'ไม่มียอดขายในช่วงนี้', sorts: [{ key: 'amount', label: 'ยอดเงิน' }, { key: 'count', label: 'จำนวนบิล' }] },
    { key: 'restock', label: 'ควรเติมของ', note: 'สินค้าขายดีที่ของในโกดังจะหมดภายใน 14 วัน คิดจากยอดขาย 30 วันล่าสุดเสมอ ไม่ขึ้นกับช่วงเวลาที่เลือก (ไม่รวมของบนรถ)', empty: 'ยังไม่มีสินค้าขายดีที่ใกล้หมด' },
    { key: 'trucks', label: 'ยอดตามรถ', note: NET_NOTE, empty: 'ไม่มียอดขายในช่วงนี้' },
]

const userStore = useUserStore()
const canView = computed(() => ['admin', 'warehouse'].includes(userStore.userData?.role))

const isOpen = ref(false)
const loading = ref(false)
const error = ref('')
const period = ref('month')
const tab = ref('products')
const sort = ref('amount')
const customStart = ref('')
const customEnd = ref('')
const results = ref({}) // เก็บผลตามช่วงวันที่ จะได้ไม่ดึงซ้ำ
const shownKey = ref('')
let latestRequest = 0

const activeTab = computed(() => TABS.find((t) => t.key === tab.value))
const current = computed(() => results.value[shownKey.value])

// ใช้วันที่ของเครื่อง ไม่ใช้ toISOString เพราะเป็นเวลา UTC
const day = (d) => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`

const range = computed(() => {
    const now = new Date()
    const y = now.getFullYear()
    const m = now.getMonth()
    if (period.value === 'month') return { start_date: day(new Date(y, m, 1)), end_date: day(now) }
    if (period.value === 'lastMonth') return { start_date: day(new Date(y, m - 1, 1)), end_date: day(new Date(y, m, 0)) }
    if (period.value === 'days30') return { start_date: day(new Date(y, m, now.getDate() - 29)), end_date: day(now) }
    if (!customStart.value || !customEnd.value) return null
    return { start_date: customStart.value, end_date: customEnd.value }
})

const open = () => {
    isOpen.value = true
    if (!current.value) load()
}

const selectPeriod = (key) => {
    period.value = key
    error.value = ''
    if (key === 'custom') {
        // รอให้เลือกวันที่และกดดูข้อมูลก่อน
        latestRequest++
        loading.value = false
        shownKey.value = ''
    } else {
        load()
    }
}

const load = async (force = false) => {
    if (!range.value) return
    const params = range.value
    const key = `${params.start_date}|${params.end_date}`
    const request = ++latestRequest
    error.value = ''
    shownKey.value = key
    if (results.value[key] && !force) {
        loading.value = false
        return
    }
    loading.value = true
    try {
        const { data } = await axios.get('/sell-logs/insights', { params })
        const loadedAt = new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
        results.value[key] = { data, loadedAt }
    } catch (e) {
        if (request === latestRequest) error.value = e.response?.data?.message || 'โหลดข้อมูลไม่สำเร็จ'
    } finally {
        if (request === latestRequest) loading.value = false
    }
}

const money = (n) => new Intl.NumberFormat('th-TH', { style: 'currency', currency: 'THB', maximumFractionDigits: 0 }).format(n)
const count = (n) => new Intl.NumberFormat('th-TH').format(n)

const rows = computed(() => {
    const data = current.value?.data
    if (!data) return []
    const byCount = sort.value === 'count'
    if (tab.value === 'restock') {
        return data.restock.map((r) => ({
            id: r.product_id,
            name: r.name || `สินค้า #${r.product_id}`,
            code: r.product_code,
            detail: `ขายไป ${count(r.quantity)} ${r.unit || 'ชิ้น'}ใน 30 วันล่าสุด`,
            primary: r.warehouse_quantity <= 0 ? 'หมดแล้ว' : r.days_left < 1 ? 'พอไม่ถึง 1 วัน' : `พออีก ~${r.days_left} วัน`,
            secondary: `เหลือในโกดัง ${count(r.warehouse_quantity)}`,
            urgent: r.days_left < 3,
        }))
    }
    const [list, field, unit, describe] = {
        products: [byCount ? data.products_by_quantity : data.products_by_amount, 'quantity', null,
            (r) => ({ id: r.product_id, name: r.name || `สินค้า #${r.product_id}`, code: r.product_code })],
        customers: [byCount ? data.customers_by_bills : data.customers_by_amount, 'bills', 'บิล',
            (r) => ({ id: r.customer_id, name: r.name || 'ไม่ระบุลูกค้า', code: r.customer_no })],
        trucks: [data.trucks, 'bills', 'บิล',
            (r) => ({ id: r.truck_id || 0, name: r.plate_number || r.truck_name || `รถ #${r.truck_id}`, code: r.truck_id ? r.truck_name : '' })],
    }[tab.value]
    const key = byCount && tab.value !== 'trucks' ? field : 'amount'
    const max = Math.max(...list.map((r) => r[key]), 1)
    return list.map((r) => {
        const amount = money(r.amount)
        const units = `${count(r[field])} ${unit || r.unit || 'ชิ้น'}`
        return {
            ...describe(r),
            percent: (r[key] / max) * 100,
            primary: key === 'amount' ? amount : units,
            secondary: key === 'amount' ? units : amount,
        }
    })
})
</script>

<style scoped>
.insights-card {
    background: #ffffff;
    border: 1px solid var(--border-color);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
    padding: 20px 24px;
}

.insights-header,
.tab-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.insights-title {
    display: flex;
    align-items: center;
    gap: 10px;
    margin: 0 0 4px;
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--text-primary);
}

.insights-title i {
    color: var(--primary-color);
}

.insights-subtitle,
.tab-note,
.loaded-at {
    margin: 0;
    font-size: 0.82rem;
    color: #64748b;
}

.header-actions,
.period-row,
.custom-range {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
}

.insights-card button {
    font-family: inherit;
    font-size: 0.88rem;
    cursor: pointer;
}

.insights-card button:disabled {
    opacity: 0.55;
    cursor: not-allowed;
}

.insights-card button:focus-visible {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

.open-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 10px 18px;
    border: none;
    border-radius: 10px;
    background: var(--primary-color);
    color: #ffffff;
    font-weight: 600;
}

.ghost-btn,
.chip {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 7px 14px;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    background: #ffffff;
    color: #334155;
}

.chip {
    border-radius: 999px;
}

.chip.active {
    background: var(--primary-light);
    border-color: var(--primary-color);
    color: var(--primary-color);
    font-weight: 600;
}

.insights-body {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin-top: 18px;
    padding-top: 18px;
    border-top: 1px solid var(--border-color);
}

.custom-range input {
    padding: 6px 10px;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    font: inherit;
    font-size: 0.88rem;
}

.tab-row {
    border-bottom: 1px solid var(--border-color);
}

.tabs {
    display: flex;
    overflow-x: auto;
}

.tab {
    padding: 10px 14px;
    border: none;
    border-bottom: 2px solid transparent;
    background: none;
    color: #64748b;
    white-space: nowrap;
}

.tab.active {
    border-bottom-color: var(--primary-color);
    color: var(--primary-color);
    font-weight: 700;
}

.sort-toggle {
    display: flex;
    padding: 3px;
    border-radius: 8px;
    background: #f1f5f9;
}

.sort-toggle button {
    padding: 5px 12px;
    border: none;
    border-radius: 6px;
    background: none;
    color: #64748b;
}

.sort-toggle button.active {
    background: #ffffff;
    color: var(--text-primary);
    font-weight: 600;
    box-shadow: var(--shadow-sm);
}

.rank-list {
    margin: 0;
    padding: 0;
    list-style: none;
}

.rank-row {
    display: grid;
    grid-template-columns: 32px minmax(0, 1fr) auto;
    align-items: center;
    gap: 14px;
    padding: 10px 0;
}

.rank-row + .rank-row {
    border-top: 1px solid #f1f5f9;
}

.rank {
    width: 28px;
    height: 28px;
    line-height: 28px;
    border-radius: 50%;
    background: #f1f5f9;
    color: #475569;
    font-size: 0.82rem;
    font-weight: 700;
    text-align: center;
}

.rank.top {
    background: var(--primary-color);
    color: #ffffff;
}

.rank-name {
    overflow: hidden;
    color: var(--text-primary);
    font-weight: 600;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.rank-name small {
    margin-left: 4px;
    color: #64748b;
    font-weight: 400;
}

.bar {
    height: 8px;
    margin-top: 6px;
    border-radius: 4px;
    background: #f1f5f9;
}

.bar div {
    height: 100%;
    min-width: 4px;
    border-radius: 4px;
    background: var(--primary-color);
}

.restock-detail,
.rank-values span {
    color: #64748b;
    font-size: 0.82rem;
}

.rank-values {
    display: flex;
    flex-direction: column;
    min-width: 110px;
    text-align: right;
    font-variant-numeric: tabular-nums;
}

.rank-values strong {
    color: var(--text-primary);
}

.rank-values strong.urgent {
    color: #dc2626;
}

.state {
    padding: 36px 16px;
    color: #64748b;
    text-align: center;
}

.state.error {
    color: #dc2626;
}

.skeleton div {
    height: 40px;
    margin: 10px 0;
    border-radius: 8px;
    background: #f1f5f9;
    animation: pulse 1.2s ease-in-out infinite;
}

@keyframes pulse {
    50% { opacity: 0.5; }
}

@media (prefers-reduced-motion: reduce) {
    .skeleton div { animation: none; }
}

@media (max-width: 600px) {
    .insights-card { padding: 16px; }
    .tabs { display: grid; grid-template-columns: 1fr 1fr; width: 100%; overflow: visible; }
    .sort-toggle { width: 100%; margin-bottom: 12px; }
    .sort-toggle button { flex: 1; }
    .rank-row { gap: 10px; }
    .rank-values { min-width: 84px; font-size: 0.88rem; }
}
</style>
