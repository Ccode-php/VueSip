<!-- views/calls/CallResults.vue -->
<script setup>
import { computed, onMounted, onUnmounted, reactive, ref, watch } from 'vue'

import campaignService from '../../services/campaignService'
import callResultService from '../../services/callResultService'
import {
    STATUS_FILTERS,
    callNote,
    formatDateTime,
    formatDuration,
    groupStatus,
} from '../../utils/callStatus'

const PER_PAGE = 50

// Server natijalarni ABONENT bo'yicha guruhlab beradi: { key, campaign, name, group_name, items: [raqamlar] }
const groups = ref([])
const campaigns = ref([])

const loading = ref(false)
const exporting = ref(false)
const error = ref('')

const page = ref(1)
const lastPage = ref(1)
const total = ref(0)

const filters = reactive({
    campaign_id: '',
    status: '',
    search: '',
})

let searchTimer = null

function buildParams(extra = {}) {
    const params = { ...extra }

    if (filters.campaign_id) params.campaign_id = filters.campaign_id
    if (filters.status) params.status = filters.status
    if (filters.search.trim()) params.search = filters.search.trim()

    return params
}

async function load() {
    loading.value = true
    error.value = ''

    try {
        const response = await callResultService.getAll(
            buildParams({ page: page.value, per_page: PER_PAGE })
        )

        groups.value = Array.isArray(response.data) ? response.data : []
        lastPage.value = response.last_page || 1
        total.value = response.total || 0
    } catch (e) {
        console.error('Natijalarni yuklashda xatolik:', e)

        error.value =
            e.response?.data?.message ||
            'Natijalarni yuklashda xatolik yuz berdi.'
    } finally {
        loading.value = false
    }
}

async function loadCampaigns() {
    try {
        const response = await campaignService.getAll()

        campaigns.value = response.data || []
    } catch (e) {
        console.error(e)
    }
}

function goToPage(value) {
    if (value < 1 || value > lastPage.value || value === page.value) {
        return
    }

    page.value = value
    load()
}

// Filtr o'zgarganda 1-sahifadan boshlaymiz
watch(() => [filters.campaign_id, filters.status], () => {
    page.value = 1
    load()
})

// Qidiruvda har bir harfga so'rov yubormaslik uchun biroz kutamiz
watch(() => filters.search, () => {
    clearTimeout(searchTimer)

    searchTimer = setTimeout(() => {
        page.value = 1
        load()
    }, 400)
})

// Filtrga mos hamma abonentlarni bo'lib-bo'lib olamiz (eksport va chop etish uchun)
async function fetchAllGroups() {
    const all = []
    let current = 1
    let last = 1

    do {
        const response = await callResultService.getAll(
            buildParams({ page: current, per_page: 1000 })
        )

        all.push(...(response.data || []))

        last = response.last_page || 1
        current += 1
    } while (current <= last && all.length < 50000)

    return all
}

async function exportToExcel() {
    if (!total.value) {
        alert('Eksport qilish uchun ma’lumot yo‘q.')
        return
    }

    exporting.value = true

    try {
        const all = await fetchAllGroups()

        const rows = []
        let number = 0

        for (const g of all) {
            g.items.forEach((item, index) => {
                const first = index === 0

                if (first) number += 1

                // Filtr/saralash ishlashi uchun abonent ma'lumoti va holati HAR BIR qatorda takrorlanadi
                rows.push({
                    '#': number,
                    'Kampaniya': g.campaign?.name || '',
                    'Kategoriya': g.group_name || '',
                    'Abonent': g.name,
                    'Raqam': item.phone,
                    'Holat': groupStatus(g).label,
                    'Urinish': `${item.attempt} / ${item.max_attempts}`,
                    'Davomiyligi': formatDuration(item.duration),
                    'Boshlangan': formatDateTime(item.started_at),
                    'Tugagan': formatDateTime(item.finished_at),
                    'Izoh': callNote(item, g.items),
                })
            })
        }

        // exceljs: katak chiziqlari, chop etish sozlamalari va filtr bilan (xlsx kutubxonasi stil bera olmaydi)
        const ExcelJS = (await import('exceljs')).default
        const workbook = new ExcelJS.Workbook()

        const worksheet = workbook.addWorksheet('Hisobot', {
            views: [{ state: 'frozen', ySplit: 1 }],
            pageSetup: {
                paperSize: 9,                 // A4
                orientation: 'landscape',     // yotiq
                fitToPage: true,
                fitToWidth: 1,                // hamma ustun bitta sahifa eniga sig'adi
                fitToHeight: 0,               // balandligi cheksiz
                printTitlesRow: '1:1',        // sarlavha har sahifada takrorlanadi
                showGridLines: true,
                horizontalCentered: true,
                margins: { left: 0.3, right: 0.3, top: 0.4, bottom: 0.4, header: 0.2, footer: 0.2 },
            },
        })

        const columns = [
            ['#', 6], ['Kampaniya', 22], ['Kategoriya', 18], ['Abonent', 26], ['Raqam', 16],
            ['Holat', 14], ['Urinish', 10], ['Davomiyligi', 13], ['Boshlangan', 18], ['Tugagan', 18], ['Izoh', 48],
        ]

        worksheet.columns = columns.map(([header, width]) => ({ header, key: header, width }))
        worksheet.addRows(rows)

        const border = {
            top: { style: 'thin' }, left: { style: 'thin' },
            bottom: { style: 'thin' }, right: { style: 'thin' },
        }

        worksheet.eachRow((row, rowNumber) => {
            row.eachCell({ includeEmpty: true }, cell => {
                cell.border = border
                cell.alignment = { vertical: 'top', wrapText: true, horizontal: cell.col === 1 ? 'center' : 'left' }

                if (rowNumber === 1) {
                    cell.font = { bold: true }
                    cell.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFE5E5E5' } }
                    cell.alignment = { vertical: 'middle', horizontal: 'center', wrapText: true }
                }
            })
        })

        worksheet.autoFilter = { from: 'A1', to: `K${Math.max(rows.length, 1) + 1}` }

        const buffer = await workbook.xlsx.writeBuffer()
        const url = URL.createObjectURL(new Blob([buffer], {
            type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        }))
        const link = document.createElement('a')

        link.href = url
        link.download = `Qongiroq_natijalari_${new Date().toISOString().slice(0, 10)}.xlsx`
        document.body.appendChild(link)
        link.click()
        link.remove()
        setTimeout(() => URL.revokeObjectURL(url), 1000)
    } catch (e) {
        console.error(e)
        alert('Excel faylni tayyorlashda xatolik yuz berdi.')
    } finally {
        exporting.value = false
    }
}

onMounted(() => {
    loadCampaigns()
    load()
})

onUnmounted(() => {
    clearTimeout(searchTimer)
})
</script>

<template>
    <div class="page">
        <div class="page-header">
            <div>
                <h1>Qo‘ng‘iroqlar natijalari</h1>
                <p class="page-description">
                    Barcha kampaniyalar bo‘yicha natijalar va Excel eksport.
                </p>
            </div>

            <div class="actions">
                <button
                    class="btn btn-primary"
                    type="button"
                    :disabled="exporting || !total"
                    @click="exportToExcel"
                >
                    {{ exporting ? 'Tayyorlanmoqda...' : '📥 Excelga yuklash (.xlsx)' }}
                </button>
            </div>
        </div>

        <div class="card">
            <div class="cs-toolbar">
                <input
                    v-model="filters.search"
                    type="text"
                    placeholder="Abonent ismi yoki telefon bo‘yicha qidirish..."
                    class="form-control cs-grow"
                />

                <select v-model="filters.campaign_id" class="form-control">
                    <option value="">Barcha kampaniyalar</option>
                    <option
                        v-for="campaign in campaigns"
                        :key="campaign.id"
                        :value="campaign.id"
                    >
                        {{ campaign.name }}
                    </option>
                </select>

                <select v-model="filters.status" class="form-control">
                    <option
                        v-for="option in STATUS_FILTERS"
                        :key="option.value"
                        :value="option.value"
                    >
                        {{ option.label }}
                    </option>
                </select>
            </div>

            <div v-if="error" class="alert alert-error">{{ error }}</div>

            <div v-if="loading" class="loading">Ma’lumotlar yuklanmoqda...</div>

            <div v-else-if="!groups.length" class="empty">
                Qo‘ng‘iroq natijalari topilmadi.
            </div>

            <div v-else class="table-wrapper">
                <table class="table">
                    <thead>
                        <tr>
                            <th>Kampaniya</th>
                            <th>Kategoriya</th>
                            <th>Abonent</th>
                            <th>Telefon</th>
                            <th>Holat</th>
                            <th>Urinish</th>
                            <th>Davomiylik</th>
                            <th>Vaqt</th>
                            <th>Izoh</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="g in groups" :key="g.key">
                            <td>{{ g.campaign?.name || '—' }}</td>
                            <td>{{ g.group_name || '—' }}</td>
                            <td><strong>{{ g.name }}</strong></td>
                            <td>
                                <div v-for="item in g.items" :key="item.id" class="cs-line">
                                    {{ item.phone }}
                                </div>
                            </td>
                            <td>
                                <span class="cs-badge" :class="groupStatus(g).cls">
                                    {{ groupStatus(g).label }}
                                </span>
                            </td>
                            <td>
                                <div v-for="item in g.items" :key="item.id" class="cs-line">
                                    {{ item.attempt }} / {{ item.max_attempts }}
                                </div>
                            </td>
                            <td>
                                <div v-for="item in g.items" :key="item.id" class="cs-line">
                                    {{ formatDuration(item.duration) }}
                                </div>
                            </td>
                            <td>
                                <div v-for="item in g.items" :key="item.id" class="cs-line">
                                    {{ formatDateTime(item.started_at) }}
                                </div>
                            </td>
                            <td>
                                <div v-for="item in g.items" :key="item.id" class="cs-line">
                                    {{ callNote(item, g.items) }}
                                </div>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div v-if="groups.length" class="cs-pager">
                <span>
                    Jami: {{ total }} ta abonent · {{ page }} / {{ lastPage }}-sahifa
                </span>

                <div class="cs-pager-buttons">
                    <button
                        type="button"
                        class="btn btn-secondary"
                        :disabled="page <= 1 || loading"
                        @click="goToPage(page - 1)"
                    >
                        ← Oldingi
                    </button>

                    <button
                        type="button"
                        class="btn btn-secondary"
                        :disabled="page >= lastPage || loading"
                        @click="goToPage(page + 1)"
                    >
                        Keyingi →
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>