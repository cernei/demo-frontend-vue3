<script setup>
import {onMounted, ref} from 'vue'
import http from '@libs/http.js'
import FormBuilderGrid from './core/FormBuilderGrid.vue'
import {useForm} from '@libs/useForm.js'

const loading = ref(true)
const error = ref('')
const aiSuggestion = ref('');
const help = ref(true);

const searchLayout = [['query']]
const searchConfig = {query: {component: 'text', label: 'Ask AI', validation: {}}}
const {form: searchForm} = useForm(searchConfig, {query: ''})

async function search() {
  if (!searchForm.submit()) return

  error.value = ''
  try {
    help.value = false;
    loading.value = true;
    const result = await http.post('/ai/search', searchForm.state);
    aiSuggestion.value = result.data.results;
  } catch (requestError) {
    error.value = requestError.response?.data?.message || requestError.message || 'Unable to search for product suggestions.'
  } finally {
    loading.value = false;
  }
}

const dashboardData = ref({})

const widgets = [
  {
    title: 'Orders',
    items: [{label: 'Unprocessed orders', group: 'orders', key: 'unprocessed'}],
    icon: '🛍️',
    color: 'orders'
  },
  {
    title: 'Products',
    items: [{label: 'Best-selling product', group: 'products', key: 'bestSelling'}],
    icon: '📦',
    color: 'products'
  },
  {
    title: 'Warehouse', items: [
      {label: 'Total items', group: 'warehouse', key: 'totalItems'},
    ], icon: '🏬', color: 'warehouse'
  },
]

function itemValue(group, key) {
  const value = dashboardData.value?.[group]?.[key]
  if (value === undefined || value === null) return '—'
  if (Array.isArray(value)) return value.length
  if (typeof value === 'object') {
    return value.name ?? value.title ?? value.product_name ?? value.data?.name ?? JSON.stringify(value)
  }
  return value
}

onMounted(async () => {
  try {
    const response = await http.get('/dashboard')
    dashboardData.value = response.data?.data ?? response.data ?? {}
  } catch (requestError) {
    error.value = requestError.response?.status
        ? `Unable to load dashboard (${requestError.response.status}).`
        : requestError.message || 'Unable to load dashboard.'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <main class="min-h-screen p-4 md:p-6 lg:p-6 text-900 surface-ground">
    <header class="mb-5">
      <h1 class="m-0 text-3xl font-bold text-base line-height-1">Dashboard</h1>
    </header>
    <div class="grid">
      <div class="col-12 lg:col-8 mb-5 p-2">
        <div class="border-1 border-200 p-4 h-full border-round-xl surface-card shadow-2">
          <form class="flex align-items-end gap-3 w-full" role="search" @submit.prevent="search">
            <FormBuilderGrid class="flex-1" :form="searchForm" :layout="searchLayout"/>
            <Button type="submit" label="Search" icon="pi pi-search"/>
          </form>
          <div class="mt-2">
            <template v-if="loading || help">
              <div v-if="loading" class="text-700">Loading...</div>
              <div v-if="help" class="text-700">Describe your situation or exact product you want to find. You can use
                any language.
              </div>
            </template>
            <template v-else>
              <div class="pt-2">
                <div v-for="product in aiSuggestion" :key="product.id" class="p-1">
                  {{ product.name }} - <b>${{ product.price }}</b>
                </div>
              </div>
            </template>
          </div>
          <p v-if="error" class="m-0 mb-4 p-3 border-round text-red-700 bg-red-100" role="alert">{{ error }}</p>
        </div>
      </div>
      <div class="col-12 lg:col-4">
        <section class="grid" aria-label="Dashboard overview">
          <article v-for="widget in widgets" :key="widget.title" class="col-12 md:col-6 lg:col-12">
            <div class="p-4 border-1 border-200 border-round-lg surface-card shadow-1">
              <div class="flex align-items-center gap-3 pb-3 border-bottom-1 border-100">
                <span class="flex align-items-center justify-content-center border-round-lg w-3rem h-3rem text-xl"
                      :class="{ 'bg-blue-50': widget.color === 'orders', 'bg-green-50': widget.color === 'products', 'bg-orange-50': widget.color === 'warehouse' }"
                      aria-hidden="true">{{ widget.icon }}</span>
                <h2 class="m-0 text-lg font-semibold">{{ widget.title }}</h2>
              </div>
              <ul class="grid gap-1 mt-3 mb-0 p-0 list-none">
                <li v-for="item in widget.items" :key="item.label"
                    class="flex align-items-center justify-content-between text-700 py-2">
                  <span>{{ item.label }}</span>
                  <strong v-if="loading" class="ml-3 text-900 text-right">…</strong>
                  <strong v-else class="ml-3 text-900 text-right">{{ itemValue(item.group, item.key) }}</strong>
                </li>
              </ul>
            </div>
          </article>
        </section>
      </div>
    </div>


  </main>
</template>

