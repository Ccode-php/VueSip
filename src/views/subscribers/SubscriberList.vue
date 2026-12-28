<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import {
    Plus,
    Pencil,
    Trash2,
    Search,
    Users,
    FolderPlus,
    RefreshCw,
    ChevronDown,
    X,
} from 'lucide-vue-next'
import * as XLSX from 'xlsx'

import subscriberService from '../../services/subscriberService'
import subscriberGroupService from '../../services/subscriberGroupService'

const router = useRouter()

const PER_PAGE = 50
const EXPORT_PER_PAGE = 500
const IMPORT_CHUNK = 200
const PREVIEW_LIMIT = 100

const subscribers = ref([])
const groups = ref([])

const page = ref(1)
const lastPage = ref(1)
const total = ref(0)

const loading = ref(false)
const error = ref('')

const search = ref('')
const selectedGroup = ref('')

const showGroupModal = ref(false)
const groupSaving = ref(false)
const groupError = ref('')
const editingGroupId = ref(null)

const groupForm = ref({
    name: '',
    enabled: true,
    parent_id: null,
})

// "Kategoriyalar" kartasi: avval yopiq turadi, holat brauzerda eslab qolinadi.
const CATEGORIES_KEY = 'subscribers.categoriesOpen'

function readCategoriesOpen() {
    try {
        return localStorage.getItem(CATEGORIES_KEY) === '1'
    } catch {
        return false
    }
}

const categoriesOpen = ref(readCategoriesOpen())

function toggleCategories() {
    categoriesOpen.value = !categoriesOpen.value

    try {
        localStorage.setItem(CATEGORIES_KEY, categoriesOpen.value ? '1' : '0')
    } catch {
        // Brauzer saqlashga ruxsat bermasa ham sahifa ishlayveradi.
    }
}

const importFile = ref(null)
const importPreview = ref([])
const importing = ref(false)
const importResult = ref(null)
const importProgress = ref({ done: 0, total: 0 })
const exporting = ref(false)

const filteredSubscribers = computed(() => subscribers.value)

// Server abonentlarni kategoriya bo'yicha tartiblab beradi; kategoriya o'zgargan joyga sarlavha qator qo'yiladi.
const tableRows = computed(() => {
    const result = []
    let previous = Symbol('start')
    let number = (page.value - 1) * PER_PAGE

    for (const subscriber of subscribers.value) {
        const key = subscriber.subscriber_group_id ?? null

        if (key !== previous) {
            previous = key

            const group = key == null
                ? null
                : groups.value.find(item => String(item.id) === String(key)) || subscriber.group

            result.push({
                type: 'header',
                key: `h-${key ?? 'none'}-${subscriber.id}`,
                label: group ? getGroupLabel(group) : 'Kategoriyasiz',
                count: group?.subscribers_count,
            })
        }

        result.push({ type: 'subscriber', key: `s-${subscriber.id}`, subscriber, no: ++number })
    }

    return result
})

const previewRows = computed(() => importPreview.value.slice(0, PREVIEW_LIMIT))
const shownErrors = computed(() => (importResult.value?.errors || []).slice(0, 100))

// Har qanday chuqurlikdagi kategoriyalarni daraxt bo‘yicha tekis ro‘yxatga aylantiradi.
// depth qiymati UI da ichki kategoriyalarni surib ko‘rsatish uchun ishlatiladi.
const displayGroups = computed(() => {
    const byParent = new Map()

    for (const group of groups.value) {
        const key = group.parent_id == null ? 'root' : String(group.parent_id)
        if (!byParent.has(key)) byParent.set(key, [])
        byParent.get(key).push(group)
    }

    const sortByName = list => list.sort((a, b) =>
        String(a.name || '').localeCompare(String(b.name || ''), 'uz')
    )

    for (const list of byParent.values()) sortByName(list)

    const ordered = []
    const visited = new Set()

    function walk(parentId, depth) {
        const key = parentId == null ? 'root' : String(parentId)
        for (const group of byParent.get(key) || []) {
            const id = String(group.id)
            if (visited.has(id)) continue
            visited.add(id)
            ordered.push({ ...group, depth })
            walk(group.id, depth + 1)
        }
    }

    walk(null, 0)

    // Noto‘g‘ri parent_id yoki eski ma’lumot bo‘lsa ham elementlar yo‘qolmasin.
    for (const group of groups.value) {
        if (visited.has(String(group.id))) continue
        visited.add(String(group.id))
        ordered.push({ ...group, depth: 0 })
        walk(group.id, 1)
    }

    return ordered
})

// Tahrirlanayotgan kategoriyaning o‘zi va uning avlodlari ota sifatida tanlanmaydi.
const parentGroups = computed(() => {
    const forbidden = new Set()
    const childrenByParent = new Map()

    for (const group of groups.value) {
        if (group.parent_id == null) continue
        const key = String(group.parent_id)
        if (!childrenByParent.has(key)) childrenByParent.set(key, [])
        childrenByParent.get(key).push(group)
    }

    function addDescendants(id) {
        const key = String(id)
        for (const child of childrenByParent.get(key) || []) {
            const childId = String(child.id)
            if (forbidden.has(childId)) continue
            forbidden.add(childId)
            addDescendants(child.id)
        }
    }

    if (editingGroupId.value != null) {
        forbidden.add(String(editingGroupId.value))
        addDescendants(editingGroupId.value)
    }

    return [...groups.value]
        .filter(group => !forbidden.has(String(group.id)))
        .sort((a, b) => getGroupLabel(a).localeCompare(getGroupLabel(b), 'uz'))
})

// Kategoriyaning to‘liq yo‘lini qaytaradi: Student → 1-kurs → 101-guruh.
function getGroupLabel(group) {
    if (!group) return '—'

    const names = []
    const visited = new Set()
    let current = group

    while (current && !visited.has(String(current.id))) {
        visited.add(String(current.id))
        if (current.name) names.unshift(current.name)

        if (current.parent_id == null) break
        current = groups.value.find(
            item => String(item.id) === String(current.parent_id)
        )
    }

    return names.join(' → ') || '—'
}

function getParentName(group) {
    const parent = groups.value.find(
        item => String(item.id) === String(group?.parent_id)
    )

    return parent?.name || '—'
}

function getSubscriberPhones(subscriber) {
    const phones = Array.isArray(subscriber?.phones)
        ? subscriber.phones
        : []

    return [...phones]
        .filter(phone => phone && phone.phone)
        .sort((a, b) => Number(Boolean(b.is_primary)) - Number(Boolean(a.is_primary)))
}

function getErrorMessage(err, fallback) {
    const validationErrors = err.response?.data?.errors

    if (validationErrors) {
        return Object.values(validationErrors).flat().join(' ')
    }

    return err.response?.data?.message || fallback
}

async function loadGroups() {
    const response = await subscriberGroupService.getAll()
    groups.value = Array.isArray(response?.data) ? response.data : []
}

function buildParams(extra = {}) {
    const params = { ...extra }

    if (search.value.trim()) {
        params.search = search.value.trim()
    }

    if (selectedGroup.value !== '') {
        params.group_id = selectedGroup.value
    }

    return params
}

async function loadSubscribers() {
    loading.value = true
    error.value = ''

    try {
        const response = await subscriberService.getAll(
            buildParams({ page: page.value, per_page: PER_PAGE })
        )

        // Oxirgi sahifadagi hamma abonent o'chirilgan bo'lsa, bitta sahifa orqaga qaytamiz.
        if (response?.last_page && page.value > response.last_page) {
            page.value = response.last_page
            return loadSubscribers()
        }

        subscribers.value = Array.isArray(response?.data) ? response.data : []
        total.value = Number(response?.total ?? subscribers.value.length)
        lastPage.value = Number(response?.last_page ?? 1)
    } catch (err) {
        console.error('Abonentlarni yuklash xatosi:', err)
        subscribers.value = []
        total.value = 0
        lastPage.value = 1
        error.value = getErrorMessage(
            err,
            'Abonentlarni yuklashda xatolik yuz berdi.'
        )
    } finally {
        loading.value = false
    }
}

// Qidiruv yoki kategoriya o'zgarsa, 1-sahifadan boshlanadi.
function applyFilters() {
    page.value = 1
    return loadSubscribers()
}

function goToPage(value) {
    if (value < 1 || value > lastPage.value || value === page.value) return

    page.value = value
    loadSubscribers()
}

// Kategoriya kartasini bosish: shu kategoriya (va ichkilari) bo'yicha filtr; yana bossa, filtr olinadi.
function selectGroup(group) {
    selectedGroup.value = String(selectedGroup.value) === String(group.id) ? '' : group.id
    applyFilters()
}

async function loadAll() {
    error.value = ''

    try {
        await Promise.all([
            loadGroups(),
            loadSubscribers(),
        ])
    } catch (err) {
        console.error('Ma’lumotlarni yuklash xatosi:', err)
        error.value = getErrorMessage(
            err,
            'Ma’lumotlarni yuklashda xatolik yuz berdi.'
        )
    }
}

function createSubscriber() {
    router.push('/subscribers/create')
}

function editSubscriber(id) {
    router.push(`/subscribers/${id}/edit`)
}

async function deleteSubscriber(subscriber) {
    const confirmed = window.confirm(
        `"${subscriber.name}" abonentini o‘chirishni xohlaysizmi?`
    )

    if (!confirmed) return

    try {
        await subscriberService.delete(subscriber.id)
        await Promise.all([loadSubscribers(), loadGroups()])
    } catch (err) {
        console.error('Abonentni o‘chirish xatosi:', err)
        window.alert(
            getErrorMessage(err, 'Abonentni o‘chirishda xatolik yuz berdi.')
        )
    }
}

function openCreateGroup() {
    editingGroupId.value = null

    groupForm.value = {
        name: '',
        enabled: true,
        parent_id: null,
    }

    groupError.value = ''
    showGroupModal.value = true
}

function openEditGroup(group) {
    editingGroupId.value = group.id

    groupForm.value = {
        name: group.name || '',
        enabled: Boolean(group.enabled),
        parent_id: group.parent_id ?? null,
    }

    groupError.value = ''
    showGroupModal.value = true
}

function closeGroupModal() {
    if (groupSaving.value) return
    showGroupModal.value = false
}

async function saveGroup() {
    groupError.value = ''

    const name = String(groupForm.value.name || '').trim()

    if (!name) {
        groupError.value = 'Bo‘lim nomini kiriting.'
        return
    }

    groupSaving.value = true

    try {
        const data = {
            name,
            enabled: Boolean(groupForm.value.enabled),
            parent_id: groupForm.value.parent_id
                ? Number(groupForm.value.parent_id)
                : null,
        }

        if (editingGroupId.value) {
            await subscriberGroupService.update(editingGroupId.value, data)
        } else {
            await subscriberGroupService.create(data)
        }

        showGroupModal.value = false
        await loadGroups()
    } catch (err) {
        console.error('Bo‘limni saqlash xatosi:', err)
        groupError.value = getErrorMessage(
            err,
            'Bo‘limni saqlashda xatolik yuz berdi.'
        )
    } finally {
        groupSaving.value = false
    }
}

async function deleteGroup(group) {
    if (Number(group.subscribers_count || 0) > 0) {
        window.alert(
            `Bu bo‘limda ${group.subscribers_count} ta abonent bor. ` +
            'Avval abonentlarni boshqa bo‘limga o‘tkazing.'
        )
        return
    }

    if (Number(group.children_count || 0) > 0) {
        window.alert(
            'Bu bo‘limda ichki kategoriyalar bor. Avval ularni boshqa joyga o‘tkazing yoki o‘chiring.'
        )
        return
    }

    const confirmed = window.confirm(
        `"${group.name}" bo‘limini o‘chirishni xohlaysizmi?`
    )

    if (!confirmed) return

    try {
        await subscriberGroupService.delete(group.id)

        if (String(selectedGroup.value) === String(group.id)) {
            selectedGroup.value = ''
        }

        await loadAll()
    } catch (err) {
        console.error('Bo‘limni o‘chirish xatosi:', err)
        window.alert(
            getErrorMessage(err, 'Bo‘limni o‘chirishda xatolik yuz berdi.')
        )
    }
}

async function refresh() {
    await loadAll()
}

onMounted(loadAll)

// Excel import
//
// Fayl formati:   # | Kategoriya | Ism | Telefon
//   1 | 1-kurs | Ali Valiyev | +998901234567
// Ikki raqam bo'lsa ";" bilan ajratiladi: 998901234567;998911234567

const IMPORT_COLUMNS = [
    { key: 'category', label: 'Kategoriya', names: ['kategoriya', 'category', 'bo‘lim', 'bolim'] },
    { key: 'name', label: 'Ism', names: ['ism', 'name', 'fio', 'f.i.o'] },
    { key: 'phone', label: 'Telefon', names: ['telefon', 'phone', 'tel', 'raqam'] },
]

function cellText(value) {
    return String(value ?? '').trim()
}

/**
 * Excel jadvalini (qatorlar massivi) import qatorlariga aylantiradi.
 * Sarlavha qatori bo'lsa ustun nomi bo'yicha o'qiladi (ustunlar tartibi muhim emas).
 * Sarlavha bo'lmasa: "# | Kategoriya | Ism | Telefon" tartibi (yoki "#" siz 3 ustun).
 */
function parseImportMatrix(matrix) {
    const lines = matrix.filter(line => line.some(cell => cellText(cell) !== ''))

    if (!lines.length) return []

    const header = lines[0].map(cell => cellText(cell).toLowerCase())
    const index = {}
    let body

    for (const column of IMPORT_COLUMNS) {
        index[column.key] = header.findIndex(cell => column.names.includes(cell))
    }

    const hasHeader = IMPORT_COLUMNS.some(column => index[column.key] >= 0)

    if (hasHeader) {
        const missing = IMPORT_COLUMNS.filter(column => index[column.key] < 0)

        if (missing.length) {
            throw new Error(
                `Excel faylda ustun topilmadi: ${missing.map(column => column.label).join(', ')}.`
            )
        }

        body = lines.slice(1)
    } else {
        const offset = lines[0].length >= 4 ? 1 : 0

        index.category = offset
        index.name = offset + 1
        index.phone = offset + 2
        body = lines
    }

    return body
        .map(line => ({
            name: cellText(line[index.name]),
            phone: cellText(line[index.phone]),
            category: cellText(line[index.category]),
        }))
        .filter(row => row.name || row.phone || row.category)
}

function openImportFile() {
    importFile.value?.click()
}

async function handleExcelImport(event) {
    const file = event.target.files?.[0]
    if (!file) return

    importPreview.value = []
    importResult.value = null

    try {
        const buffer = await file.arrayBuffer()
        const workbook = XLSX.read(buffer, { type: 'array' })
        const sheetName = workbook.SheetNames[0]

        if (!sheetName) {
            window.alert('Excel fayl ichida varaq topilmadi.')
            return
        }

        const matrix = XLSX.utils.sheet_to_json(workbook.Sheets[sheetName], {
            header: 1,
            defval: '',
        })

        importPreview.value = parseImportMatrix(matrix)

        if (!importPreview.value.length) {
            window.alert('Excel faylda import qilinadigan qatorlar topilmadi.')
        }
    } catch (err) {
        console.error('Excel faylini o‘qish xatosi:', err)
        window.alert(err.message || 'Excel faylni o‘qib bo‘lmadi.')
    } finally {
        // Bir xil faylni qayta tanlashga ham ruxsat beradi.
        event.target.value = ''
    }
}

function clearImport() {
    importPreview.value = []
    importResult.value = null

    if (importFile.value) {
        importFile.value.value = ''
    }
}

async function startImport() {
    if (!importPreview.value.length) {
        window.alert('Import qilish uchun ma’lumot yo‘q.')
        return
    }

    const invalidRows = importPreview.value.filter(row =>
        !row.name ||
        !row.phone ||
        !row.category
    )

    if (invalidRows.length) {
        window.alert(
            `${invalidRows.length} ta qatorda ma’lumot yetishmayapti. ` +
            'Kategoriya, Ism va Telefon ustunlarini tekshiring.'
        )
        return
    }

    importing.value = true
    importResult.value = null

    const list = importPreview.value
    const totals = { total: list.length, added: 0, updated: 0, skipped: 0, errors: [] }

    importProgress.value = { done: 0, total: list.length }

    try {
        // 2000 qatorni bitta so'rovda yubormaymiz: 200 tadan bo'lib, ketma-ket.
        for (let start = 0; start < list.length; start += IMPORT_CHUNK) {
            const chunk = list.slice(start, start + IMPORT_CHUNK)

            let response

            try {
                response = await subscriberService.importSubscribers(chunk)
            } catch (err) {
                console.error('Excel import xatosi:', err)
                totals.errors.push({
                    row: start + 2,
                    message: `${start + 1}–${start + chunk.length}-qatorlar yuborilmadi: ` +
                        getErrorMessage(err, 'server xatosi.'),
                })
                break
            }

            // Xizmat Laravel javobini to‘g‘ridan-to‘g‘ri yoki data ichida qaytarishi mumkin.
            const outer = response?.data ?? response ?? {}
            const result = outer?.data && typeof outer.data === 'object'
                ? outer.data
                : outer

            totals.added += Number(result.added ?? 0)
            totals.updated += Number(result.updated ?? 0)
            totals.skipped += Number(result.skipped ?? 0)

            for (const item of Array.isArray(result.errors) ? result.errors : []) {
                // Serverdagi qator raqami shu bo'lakka nisbatan; faylga nisbatan qilamiz.
                totals.errors.push(
                    item && typeof item === 'object' && item.row
                        ? { ...item, row: start + Number(item.row) - 1 }
                        : item
                )
            }

            importProgress.value = { done: start + chunk.length, total: list.length }
        }

        importResult.value = totals
        importPreview.value = []
        page.value = 1
        selectedGroup.value = ''
        search.value = ''
        await loadAll()
    } finally {
        importing.value = false
    }
}

// Excel eksport: import fayli bilan bir xil ustunlar (# | Kategoriya | Ism | Telefon),
// shuning uchun eksport qilingan faylni qayta import qilsa bo'ladi.
async function exportSubscribers() {
    exporting.value = true

    let list = []

    try {
        // Eksport hamma sahifalarni (joriy filtr bilan) 500 tadan yuklab oladi.
        let current = 1
        let last = 1

        do {
            const response = await subscriberService.getAll(
                buildParams({ page: current, per_page: EXPORT_PER_PAGE })
            )

            list = list.concat(Array.isArray(response?.data) ? response.data : [])
            last = Number(response?.last_page ?? 1)
            current++
        } while (current <= last)
    } catch (err) {
        console.error('Eksport xatosi:', err)
        window.alert(getErrorMessage(err, 'Abonentlarni yuklashda xatolik yuz berdi.'))
        return
    } finally {
        exporting.value = false
    }

    if (!list.length) {
        window.alert('Eksport qilish uchun abonent yo‘q.')
        return
    }

    const cmp = (a, b) => String(a).localeCompare(String(b), 'uz')

    // Kategoriya bo'yicha, keyin ism bo'yicha tartiblanadi
    const rows = [...list]
        .sort((a, b) =>
            cmp(a.group?.name || '', b.group?.name || '') || cmp(a.name, b.name)
        )
        .map((s) => ({
            Kategoriya: s.group?.name || '',
            Ism: s.name,
            Telefon: (s.phones || []).map((p) => p.phone).join(';'),
        }))

    // "#" ustuni har bir varaqda 1 dan boshlanadi
    const numbered = (items) =>
        items.map((row, i) => ({ '#': i + 1, ...row }))

    const workbook = XLSX.utils.book_new()

    XLSX.utils.book_append_sheet(workbook, XLSX.utils.json_to_sheet(numbered(rows)), 'Barchasi')

    // Hamma bo'limlar tanlangan bo'lsa: har bir kategoriya uchun alohida varaq ham qo'shiladi
    if (!selectedGroup.value) {
        const byCategory = new Map()

        for (const row of rows) {
            const key = row.Kategoriya || 'Kategoriyasiz'

            if (!byCategory.has(key)) byCategory.set(key, [])
            byCategory.get(key).push(row)
        }

        const used = new Set(['barchasi'])

        for (const [name, items] of byCategory) {
            // Excel varaq nomi: 31 belgigacha, \ / ? * [ ] : bo'lmaydi, takrorlanmaydi
            const base = name.replace(/[\\/?*[\]:]/g, ' ').trim().slice(0, 28) || 'Kategoriya'
            let title = base
            let n = 2

            while (used.has(title.toLowerCase())) {
                title = `${base} ${n++}`
            }

            used.add(title.toLowerCase())
            XLSX.utils.book_append_sheet(workbook, XLSX.utils.json_to_sheet(numbered(items)), title)
        }
    }

    XLSX.writeFile(
        workbook,
        `Abonentlar_${new Date().toISOString().slice(0, 10)}.xlsx`
    )
}
</script>

<template>
    <div class="page subscribers-page">
        <div class="page-header">
            <div>
                <h1>Abonentlar</h1>
                <p class="page-description">
                    Abonentlarni kategoriyalar bo‘yicha boshqarish
                </p>
            </div>

            <div class="actions">
                <button class="btn btn-secondary" type="button" @click="openCreateGroup">
                    <FolderPlus :size="18" />
                    Bo‘lim
                </button>

                <button class="btn btn-primary" type="button" @click="createSubscriber">
                    <Plus :size="18" />
                    Abonent qo‘shish
                </button>

                <button class="btn btn-primary" type="button" @click="openImportFile">
                    📥 Excel import
                </button>

                <button class="btn btn-secondary" type="button" :disabled="exporting" @click="exportSubscribers">
                    {{ exporting ? 'Tayyorlanmoqda...' : '📤 Excel eksport' }}
                </button>

                <input ref="importFile" type="file" accept=".xlsx,.xls" hidden @change="handleExcelImport" />
            </div>
        </div>

        <div class="card filter-card">
            <div class="filter-row">
                <div class="search-box">
                    <Search :size="18" />
                    <input v-model="search" type="text" placeholder="Ism yoki telefon bo‘yicha qidirish..."
                        class="form-control" @keyup.enter="applyFilters" />
                </div>

                <select v-model="selectedGroup" class="form-control group-filter" @change="applyFilters">
                    <option value="">Barcha bo‘limlar</option>
                    <option v-for="group in displayGroups" :key="group.id" :value="group.id">
                        {{ '　'.repeat(group.depth || 0) }}{{ group.depth ? '↳ ' : '' }}{{ getGroupLabel(group) }}
                        ({{ group.subscribers_count || 0 }})
                    </option>
                </select>

                <button class="btn btn-secondary" type="button" @click="applyFilters">
                    <Search :size="17" />
                    Qidirish
                </button>

                <button class="btn btn-secondary" type="button" title="Yangilash" @click="refresh">
                    <RefreshCw :size="17" />
                </button>
            </div>
        </div>

        <!-- Kategoriyalar -->
        <div class="card">
            <div class="card-header-row" :class="{ 'card-header-row--closed': !categoriesOpen }">
                <button class="categories-toggle" type="button" :aria-expanded="categoriesOpen"
                    @click="toggleCategories">
                    <ChevronDown :size="20" class="categories-chevron" :class="{ 'is-closed': !categoriesOpen }" />

                    <span class="categories-toggle-text">
                        <span class="categories-title">
                            Kategoriyalar
                            <span class="count-badge">{{ displayGroups.length }}</span>
                        </span>

                        <span v-if="categoriesOpen" class="section-description">
                            Asosiy kategoriya va uning ichki kategoriyalarini boshqaring.
                        </span>
                    </span>
                </button>

                <button class="btn btn-secondary btn-sm" type="button" @click="openCreateGroup">
                    <FolderPlus :size="16" />
                    Kategoriya qo‘shish
                </button>
            </div>

            <div v-show="categoriesOpen">
            <div v-if="displayGroups.length" class="groups-grid">
                <div v-for="group in displayGroups" :key="group.id" class="group-card group-card--clickable" :class="{
                    'group-disabled': !group.enabled,
                    'group-child': group.parent_id != null,
                    'group-card--active': String(selectedGroup) === String(group.id)
                }" role="button" tabindex="0" :title="`${getGroupLabel(group)} abonentlarini ko‘rsatish`"
                    @click="selectGroup(group)" @keyup.enter="selectGroup(group)">
                    <div class="group-card-icon">
                        <Users :size="20" />
                    </div>

                    <div class="group-card-content">
                        <strong class="group-name" :title="getGroupLabel(group)">{{ group.name }}</strong>

                        <span class="group-meta">
                            {{ group.subscribers_count || 0 }} abonent<template
                                v-if="group.children_count"> · {{ group.children_count }} ichki</template>
                        </span>

                        <span v-if="group.parent_id != null" class="group-parent">
                            ↳ {{ getParentName(group) }}
                        </span>
                    </div>

                    <div class="group-card-actions" @click.stop>
                        <button class="icon-btn" title="Tahrirlash" type="button" @click="openEditGroup(group)">
                            <Pencil :size="16" />
                        </button>

                        <button class="icon-btn danger" title="O‘chirish" type="button" @click="deleteGroup(group)">
                            <Trash2 :size="16" />
                        </button>
                    </div>
                </div>
            </div>

            <div v-else class="empty-state small">
                <Users :size="32" />
                <p>Hozircha kategoriyalar mavjud emas.</p>
                <button class="btn btn-primary" type="button" @click="openCreateGroup">
                    Birinchi kategoriyani yaratish
                </button>
            </div>
            </div>
        </div>

        <!-- Abonentlar -->
        <div class="card">
            <div class="card-header-row">
                <div>
                    <h2>
                        Abonentlar
                        <span class="count-badge">{{ total }}</span>
                    </h2>
                </div>
            </div>

            <div v-if="error" class="alert alert-error">
                {{ error }}
            </div>

            <div v-if="loading" class="loading">
                Abonentlar yuklanmoqda...
            </div>

            <div v-else-if="tableRows.length === 0" class="empty-state">
                <Users :size="42" />
                <h3>Abonentlar topilmadi</h3>
                <p>Hozircha abonent mavjud emas yoki qidiruv natija bermadi.</p>

                <button class="btn btn-primary" type="button" @click="createSubscriber">
                    <Plus :size="18" />
                    Abonent qo‘shish
                </button>
            </div>

            <div v-else class="table-wrapper">
                <table class="table">
                    <thead>
                        <tr>
                            <th>#</th>
                            <th>Ism</th>
                            <th>Telefon</th>
                            <th>Holat</th>
                            <th>Amallar</th>
                        </tr>
                    </thead>

                    <tbody>
                        <template v-for="row in tableRows" :key="row.key">
                        <tr v-if="row.type === 'header'" class="group-header-row">
                            <td colspan="5">
                                <strong>{{ row.label }}</strong>
                                <span v-if="row.count != null" class="group-header-count">{{ row.count }} abonent</span>
                            </td>
                        </tr>

                        <tr v-else>
                            <td>{{ row.no }}</td>

                            <td>
                                <strong>{{ row.subscriber.name }}</strong>
                            </td>

                            <td>
                                <div v-if="getSubscriberPhones(row.subscriber).length" class="subscriber-phone-list">
                                    <div v-for="phone in getSubscriberPhones(row.subscriber)" :key="phone.id ?? phone.phone"
                                        class="subscriber-phone-item">
                                        <span class="subscriber-phone-number" :class="{
                                            'subscriber-phone-primary': phone.is_primary
                                        }">
                                            {{ phone.phone }}
                                        </span>

                                        <span class="subscriber-phone-label">
                                            {{ phone.is_primary ? 'Asosiy' : (phone.label || 'Qo‘shimcha') }}
                                        </span>

                                        <span v-if="phone.enabled === false" class="subscriber-phone-disabled">
                                            Nofaol
                                        </span>
                                    </div>
                                </div>

                                <span v-else class="subscriber-phone-empty">
                                    Raqam yo‘q
                                </span>
                            </td>

                            <td>
                                <span class="status-badge"
                                    :class="row.subscriber.enabled ? 'status-success' : 'status-disabled'">
                                    {{ row.subscriber.enabled ? 'Faol' : 'Nofaol' }}
                                </span>
                            </td>

                            <td>
                                <div class="table-actions">
                                    <button class="icon-btn" title="Tahrirlash" type="button"
                                        @click="editSubscriber(row.subscriber.id)">
                                        <Pencil :size="17" />
                                    </button>

                                    <button class="icon-btn danger" title="O‘chirish" type="button"
                                        @click="deleteSubscriber(row.subscriber)">
                                        <Trash2 :size="17" />
                                    </button>
                                </div>
                            </td>
                        </tr>
                        </template>
                    </tbody>
                </table>
            </div>

            <div v-if="!loading && total > 0" class="cs-pager">
                <span>
                    Jami: {{ total }} ta abonent · {{ page }} / {{ lastPage }}-sahifa
                </span>

                <div class="cs-pager-buttons">
                    <button type="button" class="btn btn-secondary" :disabled="page <= 1 || loading"
                        @click="goToPage(page - 1)">
                        ← Oldingi
                    </button>

                    <button type="button" class="btn btn-secondary" :disabled="page >= lastPage || loading"
                        @click="goToPage(page + 1)">
                        Keyingi →
                    </button>
                </div>
            </div>
        </div>

        <!-- Kategoriya yaratish/tahrirlash oynasi -->
        <div v-if="showGroupModal" class="modal-overlay" @click.self="closeGroupModal">
            <div class="modal">
                <div class="modal-header">
                    <h2>
                        {{ editingGroupId ? 'Kategoriyani tahrirlash' : 'Yangi kategoriya' }}
                    </h2>

                    <button class="icon-btn" type="button" :disabled="groupSaving" @click="closeGroupModal">
                        <X :size="20" />
                    </button>
                </div>

                <div v-if="groupError" class="alert alert-error">
                    {{ groupError }}
                </div>

                <form @submit.prevent="saveGroup">
                    <div class="form-group">
                        <label for="group-name">Kategoriya nomi</label>
                        <input id="group-name" v-model="groupForm.name" class="form-control" type="text"
                            placeholder="Masalan: Talabalar yoki 1-kurs" maxlength="255" required />
                    </div>

                    <div class="form-group">
                        <label for="group-parent">Ota kategoriya</label>
                        <select id="group-parent" v-model="groupForm.parent_id" class="form-control">
                            <option :value="null">Asosiy kategoriya</option>
                            <option v-for="parent in parentGroups" :key="parent.id" :value="parent.id">
                                {{ getGroupLabel(parent) }}
                            </option>
                        </select>
                        <small class="field-hint">
                            “Asosiy kategoriya” tanlansa, kategoriya yuqori darajada turadi.
                            Boshqa kategoriya tanlansa, uning ichki kategoriyasi bo‘ladi. Istalgan darajani tanlash
                            mumkin.
                        </small>
                    </div>

                    <div class="form-checkbox">
                        <input id="group-enabled" v-model="groupForm.enabled" type="checkbox" />
                        <label for="group-enabled">Faol</label>
                    </div>

                    <div class="modal-footer">
                        <button class="btn btn-secondary" type="button" :disabled="groupSaving"
                            @click="closeGroupModal">
                            Bekor qilish
                        </button>

                        <button class="btn btn-primary" type="submit" :disabled="groupSaving">
                            {{ groupSaving ? 'Saqlanmoqda...' : 'Saqlash' }}
                        </button>
                    </div>
                </form>
            </div>
        </div>

        <!-- Excel import ko‘rib chiqish -->
        <div v-if="importPreview.length" class="card import-card">
            <div class="import-header">
                <div>
                    <h3>Excel import</h3>
                    <p>
                        {{ importPreview.length }} ta qator topildi<template v-if="importPreview.length > PREVIEW_LIMIT"> (dastlabki {{ PREVIEW_LIMIT }} tasi ko‘rsatilmoqda)</template>.
                        Import qilishdan oldin ma’lumotlarni tekshiring.
                        Fayl ustunlari: <strong># | Kategoriya | Ism | Telefon</strong>.
                        Ikkita raqam bo‘lsa, ularni <strong>;</strong> bilan ajrating
                        (masalan, 991234567;971234567).
                    </p>
                </div>

                <button class="btn" type="button" @click="clearImport">
                    ✕ Bekor qilish
                </button>
            </div>

            <div class="table-wrapper">
                <table class="table">
                    <thead>
                        <tr>
                            <th>#</th>
                            <th>Kategoriya</th>
                            <th>Ism</th>
                            <th>Telefon</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="(row, index) in previewRows" :key="index">
                            <td>{{ index + 1 }}</td>
                            <td>{{ row.category }}</td>
                            <td>{{ row.name }}</td>
                            <td>{{ row.phone }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="actions">
                <button class="btn btn-primary" type="button" :disabled="importing" @click="startImport">
                    {{ importing
                        ? `Import qilinmoqda... ${importProgress.done} / ${importProgress.total}`
                        : 'Import qilish' }}
                </button>

                <button class="btn" type="button" :disabled="importing" @click="clearImport">
                    Bekor qilish
                </button>
            </div>
        </div>

        <!-- Excel import natijasi -->
        <div v-if="importResult" class="card">
            <h3>Import natijasi</h3>

            <div class="import-result">
                <div>
                    <strong>{{ importResult.total }}</strong>
                    <span>Jami</span>
                </div>

                <div>
                    <strong>{{ importResult.added }}</strong>
                    <span>Qo‘shildi</span>
                </div>

                <div v-if="importResult.skipped">
                    <strong>{{ importResult.skipped }}</strong>
                    <span>O‘tkazib yuborildi</span>
                </div>

                <div>
                    <strong>{{ importResult.errors.length }}</strong>
                    <span>Xatolik</span>
                </div>
            </div>

            <div v-if="importResult.errors.length" class="import-errors">
                <h4>Xatoliklar</h4>
                <ul>
                    <li v-for="(item, index) in shownErrors" :key="item.row ?? index">
                        {{ item.row ? `${item.row}-qator: ` : '' }}{{ item.message || item }}
                    </li>
                </ul>
                <p v-if="importResult.errors.length > shownErrors.length" class="section-description">
                    … va yana {{ importResult.errors.length - shownErrors.length }} ta xatolik.
                </p>
            </div>
        </div>
    </div>
</template>

<style scoped>
.group-card--clickable {
    cursor: pointer;
}

.group-card--active {
    outline: 2px solid var(--primary, #2563eb);
    outline-offset: -2px;
}

.group-header-row td {
    background: var(--bg-muted, rgba(127, 127, 127, 0.1));
    padding-top: 8px;
    padding-bottom: 8px;
}

.group-header-count {
    margin-left: 10px;
    font-size: 12px;
    opacity: 0.7;
}
</style>