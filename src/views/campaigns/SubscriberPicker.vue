<script setup>
// Kampaniyada "Alohida abonentlar" tanlash oynasi.
// Abonentlar serverdan 50 tadan (qidiruv va kategoriya filtri bilan) olinadi,
// tanlanganlar esa obyekt sifatida saqlanadi — sahifa almashganda ham yo'qolmaydi.
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

import subscriberService from '../../services/subscriberService'

const props = defineProps({
    modelValue: { type: Array, default: () => [] }, // [{ id, name, enabled, group_name }]
    groups: { type: Array, default: () => [] },
})

const emit = defineEmits(['update:modelValue'])

const PER_PAGE = 50

const items = ref([])
const loading = ref(false)
const error = ref('')

const search = ref('')
const groupId = ref('')
const page = ref(1)
const lastPage = ref(1)
const total = ref(0)

let timer = null
let requestId = 0

const selectedIds = computed(() => new Set(props.modelValue.map(item => String(item.id))))

const groupOptions = computed(() => {
    const byId = new Map(props.groups.map(group => [String(group.id), group]))

    const label = group => {
        const names = []
        const seen = new Set()
        let current = group

        while (current && !seen.has(String(current.id))) {
            seen.add(String(current.id))
            names.unshift(current.name)
            current = current.parent_id == null ? null : byId.get(String(current.parent_id))
        }

        return names.join(' → ')
    }

    return props.groups
        .map(group => ({ id: group.id, label: label(group), count: group.subscribers_count ?? 0 }))
        .sort((a, b) => a.label.localeCompare(b.label, 'uz', { numeric: true }))
})

const pageAllSelected = computed(() =>
    items.value.length > 0 && items.value.every(item => selectedIds.value.has(String(item.id)))
)

function toPicked(subscriber) {
    return {
        id: subscriber.id,
        name: subscriber.name,
        enabled: subscriber.enabled !== false,
        group_name: subscriber.group?.name || '',
    }
}

async function load() {
    const current = ++requestId

    loading.value = true
    error.value = ''

    try {
        const params = { page: page.value, per_page: PER_PAGE }

        if (search.value.trim()) params.search = search.value.trim()
        if (groupId.value !== '') params.group_id = groupId.value

        const response = await subscriberService.getAll(params)

        // Eskirgan javob yangisini bosib ketmasin
        if (current !== requestId) return

        items.value = Array.isArray(response?.data) ? response.data : []
        total.value = Number(response?.total ?? items.value.length)
        lastPage.value = Number(response?.last_page ?? 1)
    } catch (e) {
        if (current !== requestId) return

        items.value = []
        error.value = e.response?.data?.message || 'Abonentlarni yuklashda xatolik.'
    } finally {
        if (current === requestId) loading.value = false
    }
}

function resetAndLoad() {
    page.value = 1
    load()
}

function goTo(value) {
    if (value < 1 || value > lastPage.value) return

    page.value = value
    load()
}

function toggle(subscriber) {
    const id = String(subscriber.id)

    if (selectedIds.value.has(id)) {
        emit('update:modelValue', props.modelValue.filter(item => String(item.id) !== id))
    } else {
        emit('update:modelValue', [...props.modelValue, toPicked(subscriber)])
    }
}

function togglePage() {
    if (pageAllSelected.value) {
        const ids = new Set(items.value.map(item => String(item.id)))

        emit('update:modelValue', props.modelValue.filter(item => !ids.has(String(item.id))))
        return
    }

    const add = items.value
        .filter(item => !selectedIds.value.has(String(item.id)))
        .map(toPicked)

    emit('update:modelValue', [...props.modelValue, ...add])
}

function clearAll() {
    emit('update:modelValue', [])
}

watch(search, () => {
    clearTimeout(timer)
    timer = setTimeout(resetAndLoad, 350)
})

watch(groupId, resetAndLoad)

onMounted(load)
onBeforeUnmount(() => clearTimeout(timer))
</script>

<template>
    <div class="recipient-picker">
        <div class="recipient-picker-header">
            <div>
                <h3>Abonentlarni tanlang</h3>
                <p>Qidiring yoki kategoriya bo‘yicha toping. Tanlovlar sahifalar o‘rtasida saqlanadi.</p>
            </div>
            <span class="selection-count">{{ modelValue.length }} tanlandi</span>
        </div>

        <div class="picker-filters">
            <input v-model="search" class="form-control" type="text" placeholder="Ism yoki telefon bo‘yicha qidirish..." />

            <select v-model="groupId" class="form-control">
                <option value="">Barcha kategoriyalar</option>
                <option v-for="option in groupOptions" :key="option.id" :value="option.id">
                    {{ option.label }} ({{ option.count }})
                </option>
            </select>
        </div>

        <div v-if="error" class="alert alert-error">{{ error }}</div>

        <div v-if="loading && !items.length" class="empty-selection">Yuklanmoqda...</div>

        <template v-else-if="items.length">
            <div class="picker-toolbar">
                <button type="button" class="text-button" @click="togglePage">
                    {{ pageAllSelected ? 'Sahifadagi tanlovni olib tashlash' : 'Shu sahifadagilarni tanlash' }}
                </button>
            </div>

            <div class="recipient-list" :class="{ 'picker-loading': loading }">
                <label v-for="subscriber in items" :key="subscriber.id" class="recipient-row"
                    :class="{ 'recipient-row-selected': selectedIds.has(String(subscriber.id)) }">
                    <input type="checkbox" :checked="selectedIds.has(String(subscriber.id))"
                        @change="toggle(subscriber)" />
                    <span class="recipient-checkbox-mark"></span>
                    <span class="recipient-avatar">
                        {{ (subscriber.name || '?').trim().charAt(0).toUpperCase() }}
                    </span>
                    <span class="recipient-row-main">
                        <strong>{{ subscriber.name }}</strong>
                        <small>{{ subscriber.group?.name || 'Kategoriya yo‘q' }}</small>
                    </span>
                    <span class="subscriber-status"
                        :class="subscriber.enabled === false ? 'status-disabled' : 'status-enabled'">
                        {{ subscriber.enabled === false ? 'Nofaol' : 'Faol' }}
                    </span>
                </label>
            </div>

            <div class="picker-pager">
                <span>Jami: {{ total }} · {{ page }} / {{ lastPage }}-sahifa</span>

                <span class="picker-pager-buttons">
                    <button type="button" class="btn btn-secondary btn-sm" :disabled="page <= 1 || loading"
                        @click="goTo(page - 1)">
                        ← Oldingi
                    </button>
                    <button type="button" class="btn btn-secondary btn-sm" :disabled="page >= lastPage || loading"
                        @click="goTo(page + 1)">
                        Keyingi →
                    </button>
                </span>
            </div>
        </template>

        <div v-else class="empty-selection">
            Abonentlar topilmadi.
        </div>

        <div class="recipient-picker-footer">
            <span>{{ modelValue.length }} ta abonent tanlangan</span>
            <button type="button" class="text-button" @click="clearAll">
                Tanlovni tozalash
            </button>
        </div>
    </div>
</template>

<style scoped>
.picker-filters {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 10px;
}

.picker-toolbar {
    margin-bottom: 6px;
}

.picker-loading {
    opacity: 0.6;
}

.picker-pager {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-top: 10px;
    font-size: 13px;
}

.picker-pager-buttons {
    display: inline-flex;
    gap: 8px;
}

@media (max-width: 640px) {
    .picker-filters {
        grid-template-columns: 1fr;
    }
}
</style>