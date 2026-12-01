<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import type {
  AdminCardSecretBatch,
  AdminCardSecretBatchProfitOverview,
  AdminProduct,
} from '@/api/types'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import TableSkeleton from '@/components/TableSkeleton.vue'
import ListPagination from '@/components/ListPagination.vue'
import { formatDate, getLocalizedText } from '@/utils/format'
import { notifyError, notifySuccess } from '@/utils/notify'
import CardSecretBatchEditModal from './components/CardSecretBatchEditModal.vue'

const { t } = useI18n()

const loading = ref(false)
const feeSaving = ref(false)
const feeRateInput = ref('1.58')

const productOptions = ref<AdminProduct[]>([])
const batches = ref<AdminCardSecretBatch[]>([])
const overview = ref<AdminCardSecretBatchProfitOverview>({
  total_batches: 0,
  sold_out_batches: 0,
  total_cards: 0,
  sold_cards: 0,
  offline_sold_cards: 0,
  available_cards: 0,
  total_cost: '0.00',
  gross_amount: '0.00',
  discount_amount: '0.00',
  paid_amount: '0.00',
  refunded_amount: '0.00',
  offline_revenue: '0.00',
  net_revenue: '0.00',
  platform_fee_rate: '1.58',
  platform_fee_amount: '0.00',
  real_profit: '0.00',
  currency: 'CNY',
})

const filters = reactive({
  productId: '__all__',
  status: 'all',
  batchNo: '',
})

const pagination = ref({
  page: 1,
  page_size: 20,
  total: 0,
  total_page: 1,
})
const pageSizeOptions = [10, 20, 50, 100]

const editModalOpen = ref(false)
const editingBatch = ref<AdminCardSecretBatch | null>(null)

const currencySymbol = computed(() => overview.value.currency || 'CNY')

const formatAmount = (value?: string | number, currency?: string) => {
  const num = Number(value ?? 0)
  const fixed = Number.isFinite(num) ? num.toFixed(2) : '0.00'
  return `${fixed} ${currency || currencySymbol.value}`
}

const profitClass = (value?: string | number) => {
  const num = Number(value ?? 0)
  if (!Number.isFinite(num) || num === 0) return 'text-foreground'
  return num > 0 ? 'text-emerald-600 dark:text-emerald-400' : 'text-destructive'
}

const buildProductName = (batch: AdminCardSecretBatch) => {
  const title = getLocalizedText(batch.product_title || {})
  if (title) return `#${batch.product_id} ${title}`
  return `#${batch.product_id}`
}

const buildSkuLabel = (batch: AdminCardSecretBatch) => {
  const code = String(batch.sku_code || '').trim()
  const spec = batch.sku_spec_values && typeof batch.sku_spec_values === 'object'
    ? Object.entries(batch.sku_spec_values)
        .map(([k, v]) => `${k}:${v}`)
        .filter(Boolean)
        .join(' / ')
    : ''
  if (code && spec) return `${code} · ${spec}`
  if (code) return code
  if (spec) return spec
  return batch.sku_id ? `#${batch.sku_id}` : '-'
}

const loadProducts = async () => {
  try {
    const res = await adminAPI.getProducts({ page: 1, page_size: 100, fulfillment_type: 'auto' })
    const list = Array.isArray(res.data?.data) ? res.data.data : []
    productOptions.value = list
  } catch {
    productOptions.value = []
  }
}

const loadFeeSetting = async () => {
  try {
    const res = await adminAPI.getCardSecretBatchProfitSettings()
    const rate = res.data?.data?.platform_fee_rate
    if (rate !== undefined && rate !== null && String(rate).trim() !== '') {
      feeRateInput.value = String(rate)
    }
  } catch {
    // fallback 1.58
  }
}

const saveFeeSetting = async () => {
  const parsed = Number(feeRateInput.value)
  if (!Number.isFinite(parsed) || parsed < 0 || parsed > 100) {
    notifyError(t('admin.cardSecretProfits.errors.invalidFeeRate'))
    return
  }
  feeSaving.value = true
  try {
    const res = await adminAPI.updateCardSecretBatchProfitSettings({
      platform_fee_rate: parsed.toFixed(2),
    })
    feeRateInput.value = String(res.data?.data?.platform_fee_rate ?? parsed.toFixed(2))
    notifySuccess(t('admin.cardSecretProfits.alerts.feeRateSaved'))
    await fetchProfits(pagination.value.page)
  } catch (err: any) {
    notifyError(err?.response?.data?.message || err?.message || t('admin.cardSecretProfits.errors.saveFeeRateFailed'))
  } finally {
    feeSaving.value = false
  }
}

const fetchProfits = async (page = 1) => {
  loading.value = true
  try {
    const params: Record<string, unknown> = {
      page,
      page_size: pagination.value.page_size,
      status: filters.status,
    }
    if (filters.productId !== '__all__') {
      params.product_id = Number(filters.productId)
    }
    if (filters.batchNo.trim()) {
      params.batch_no = filters.batchNo.trim()
    }
    const res = await adminAPI.getCardSecretBatchProfits(params)
    const data = res.data?.data || {}
    batches.value = Array.isArray(data.items) ? data.items : []
    if (data.overview) {
      overview.value = { ...overview.value, ...data.overview }
      if (data.overview.platform_fee_rate !== undefined) {
        feeRateInput.value = String(data.overview.platform_fee_rate)
      }
    }
    if (data.pagination) {
      pagination.value = {
        page: Number(data.pagination.page || page),
        page_size: Number(data.pagination.page_size || pagination.value.page_size),
        total: Number(data.pagination.total || 0),
        total_page: Number(data.pagination.total_page || 1),
      }
    }
  } catch (err: any) {
    notifyError(err?.response?.data?.message || err?.message || t('admin.cardSecretProfits.errors.loadFailed'))
  } finally {
    loading.value = false
  }
}

const applyFilters = () => fetchProfits(1)

const resetFilters = () => {
  filters.productId = '__all__'
  filters.status = 'all'
  filters.batchNo = ''
  fetchProfits(1)
}

const changePage = (page: number) => {
  if (page < 1 || page > pagination.value.total_page) return
  fetchProfits(page)
}

const changePageSize = (size: number) => {
  if (size === pagination.value.page_size) return
  pagination.value.page_size = size
  fetchProfits(1)
}

const openEditBatch = (batch: AdminCardSecretBatch) => {
  editingBatch.value = batch
  editModalOpen.value = true
}

const handleBatchSaved = () => {
  fetchProfits(pagination.value.page)
}

onMounted(async () => {
  await Promise.all([loadProducts(), loadFeeSetting(), fetchProfits(1)])
})
</script>

<template>
  <div class="space-y-6">
    <div class="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
      <div>
        <h1 class="text-2xl font-semibold">{{ t('admin.cardSecretProfits.title') }}</h1>
        <p class="mt-1 text-sm text-muted-foreground">{{ t('admin.cardSecretProfits.subtitle') }}</p>
      </div>
      <div class="flex flex-wrap items-center gap-2 rounded-xl border border-border bg-card px-3 py-2">
        <span class="text-xs font-medium text-muted-foreground">{{ t('admin.cardSecretProfits.feeRateLabel') }}</span>
        <div class="flex items-center gap-1">
          <Input
            v-model="feeRateInput"
            type="number"
            min="0"
            max="100"
            step="0.01"
            class="h-8 w-24 text-right font-mono text-sm"
          />
          <span class="text-xs text-muted-foreground">%</span>
        </div>
        <Button size="sm" :disabled="feeSaving" @click="saveFeeSetting">
          {{ feeSaving ? t('admin.common.saving') : t('admin.common.save') }}
        </Button>
      </div>
    </div>

    <!-- Summary cards -->
    <div class="grid grid-cols-2 gap-4 md:grid-cols-3 xl:grid-cols-6">
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.batches') }}</p>
        <p class="mt-2 font-mono text-xl font-semibold text-foreground">{{ overview.total_batches }}</p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.soldOutCount', { count: overview.sold_out_batches }) }}
        </p>
      </div>
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.totalCost') }}</p>
        <p class="mt-2 font-mono text-xl font-semibold text-foreground">{{ formatAmount(overview.total_cost) }}</p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.soldCards', { sold: overview.sold_cards, total: overview.total_cards }) }}
        </p>
      </div>
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.netRevenue') }}</p>
        <p class="mt-2 font-mono text-xl font-semibold text-foreground">{{ formatAmount(overview.net_revenue) }}</p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.offlineSummary', { count: overview.offline_sold_cards, amount: overview.offline_revenue }) }}
        </p>
      </div>
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.discount') }}</p>
        <p class="mt-2 font-mono text-xl font-semibold text-amber-600 dark:text-amber-400">{{ formatAmount(overview.discount_amount) }}</p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.gross', { amount: overview.gross_amount }) }}
        </p>
      </div>
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.platformFee', { rate: overview.platform_fee_rate }) }}
        </p>
        <p class="mt-2 font-mono text-xl font-semibold text-foreground">{{ formatAmount(overview.platform_fee_amount) }}</p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ t('admin.cardSecretProfits.overview.paid', { amount: overview.paid_amount }) }}
        </p>
      </div>
      <div class="rounded-xl border border-border bg-card p-4">
        <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.realProfit') }}</p>
        <p class="mt-2 font-mono text-xl font-semibold" :class="profitClass(overview.real_profit)">
          {{ formatAmount(overview.real_profit) }}
        </p>
        <p class="mt-1 text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.overview.profitFormula') }}</p>
      </div>
    </div>

    <!-- Filters -->
    <div class="rounded-xl border border-border bg-card p-4">
      <div class="grid grid-cols-1 gap-3 md:grid-cols-4">
        <Select v-model="filters.productId" @update:model-value="applyFilters">
          <SelectTrigger>
            <SelectValue :placeholder="t('admin.cardSecretProfits.filters.allProducts')" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="__all__">{{ t('admin.cardSecretProfits.filters.allProducts') }}</SelectItem>
            <SelectItem v-for="p in productOptions" :key="p.id" :value="String(p.id)">
              #{{ p.id }} {{ getLocalizedText(p.title || {}) }}
            </SelectItem>
          </SelectContent>
        </Select>

        <Select v-model="filters.status" @update:model-value="applyFilters">
          <SelectTrigger>
            <SelectValue />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="all">{{ t('admin.cardSecretProfits.filters.statusAll') }}</SelectItem>
            <SelectItem value="selling">{{ t('admin.cardSecretProfits.filters.statusSelling') }}</SelectItem>
            <SelectItem value="sold_out">{{ t('admin.cardSecretProfits.filters.statusSoldOut') }}</SelectItem>
          </SelectContent>
        </Select>

        <Input
          v-model="filters.batchNo"
          :placeholder="t('admin.cardSecretProfits.filters.batchNoPlaceholder')"
          @keyup.enter="applyFilters"
        />

        <div class="flex items-center gap-2">
          <Button class="flex-1" @click="applyFilters">{{ t('admin.common.search') }}</Button>
          <Button variant="outline" @click="resetFilters">{{ t('admin.common.reset') }}</Button>
        </div>
      </div>
    </div>

    <!-- Table -->
    <div class="rounded-xl border border-border bg-card p-4">
      <div class="overflow-x-auto">
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>{{ t('admin.cardSecretProfits.table.batch') }}</TableHead>
              <TableHead>{{ t('admin.cardSecretProfits.table.product') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.cardSecretProfits.table.progress') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.cardSecretProfits.table.cost') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.cardSecretProfits.table.sales') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.cardSecretProfits.table.platformFee') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.cardSecretProfits.table.realProfit') }}</TableHead>
              <TableHead>{{ t('admin.cardSecretProfits.table.status') }}</TableHead>
              <TableHead class="text-right">{{ t('admin.common.actions') }}</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            <TableSkeleton v-if="loading" :columns="9" :rows="6" />
            <TableRow v-else-if="batches.length === 0">
              <TableCell colspan="9" class="py-10 text-center text-sm text-muted-foreground">
                {{ t('admin.cardSecrets.emptyBatches') }}
              </TableCell>
            </TableRow>
            <TableRow v-for="batch in batches" v-else :key="batch.id">
              <TableCell>
                <div class="font-mono text-sm font-medium text-foreground">{{ batch.batch_no || `#${batch.id}` }}</div>
                <div class="text-xs text-muted-foreground">{{ formatDate(batch.created_at) }}</div>
                <div v-if="batch.note" class="mt-0.5 max-w-[180px] truncate text-xs text-muted-foreground">{{ batch.note }}</div>
              </TableCell>
              <TableCell>
                <div class="max-w-[200px] truncate text-sm text-foreground">{{ buildProductName(batch) }}</div>
                <div class="text-xs text-muted-foreground">{{ buildSkuLabel(batch) }}</div>
              </TableCell>
              <TableCell class="text-right font-mono text-xs">
                <div class="text-foreground">{{ batch.used_count }} / {{ batch.total_count }}</div>
                <div class="text-muted-foreground">
                  {{ t('admin.cardSecretProfits.table.availableShort', { count: batch.available_count }) }}
                </div>
              </TableCell>
              <TableCell class="text-right font-mono text-xs">
                <div class="font-medium text-foreground">{{ formatAmount(batch.total_cost, batch.currency) }}</div>
                <div class="text-muted-foreground">
                  {{ t('admin.cardSecretProfits.table.unitCostShort', { cost: batch.unit_cost || '0.00' }) }}
                </div>
              </TableCell>
              <TableCell class="text-right font-mono text-xs">
                <div class="font-medium text-foreground">{{ formatAmount(batch.net_revenue, batch.currency) }}</div>
                <div v-if="Number(batch.offline_sold_count || 0) > 0" class="text-sky-600 dark:text-sky-400">
                  {{ t('admin.cardSecretProfits.table.offlineShort', { count: batch.offline_sold_count, amount: batch.offline_revenue || '0.00' }) }}
                </div>
                <div class="text-muted-foreground">
                  {{ t('admin.cardSecretProfits.table.discountRefundShort', { discount: batch.discount_amount || '0.00', refund: batch.refunded_amount || '0.00' }) }}
                </div>
              </TableCell>
              <TableCell class="text-right font-mono text-xs">
                <div class="text-foreground">{{ formatAmount(batch.platform_fee_amount, batch.currency) }}</div>
                <div class="text-muted-foreground">{{ batch.platform_fee_rate || feeRateInput }}%</div>
              </TableCell>
              <TableCell class="text-right font-mono text-xs">
                <div class="text-sm font-semibold" :class="profitClass(batch.real_profit)">
                  {{ formatAmount(batch.real_profit, batch.currency) }}
                </div>
                <div class="text-muted-foreground">{{ batch.profit_margin || '0.00' }}%</div>
              </TableCell>
              <TableCell>
                <div class="flex flex-col gap-1">
                  <span
                    class="inline-flex w-fit rounded-full px-2 py-0.5 text-[11px] font-medium"
                    :class="batch.is_sold_out ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-amber-50 text-amber-700 border border-amber-200'"
                  >
                    {{ batch.is_sold_out ? t('admin.cardSecretProfits.status.soldOut') : t('admin.cardSecretProfits.status.selling') }}
                  </span>
                  <span v-if="batch.sold_out_notified_at" class="text-[11px] text-muted-foreground">
                    {{ t('admin.cardSecretProfits.status.notified') }}
                  </span>
                </div>
              </TableCell>
              <TableCell class="text-right">
                <div class="flex justify-end gap-2">
                  <Button size="sm" variant="outline" @click="openEditBatch(batch)">
                    {{ t('admin.cardSecretProfits.actions.editCost') }}
                  </Button>
                  <Button size="sm" variant="ghost" as-child>
                    <RouterLink :to="{ path: '/card-secrets', query: { product_id: batch.product_id } }">
                      {{ t('admin.cardSecretProfits.actions.viewSecrets') }}
                    </RouterLink>
                  </Button>
                </div>
              </TableCell>
            </TableRow>
          </TableBody>
        </Table>
      </div>

      <ListPagination
        :page="pagination.page"
        :total-page="pagination.total_page"
        :total="pagination.total"
        :page-size="pagination.page_size"
        :page-size-options="pageSizeOptions"
        @change-page="changePage"
        @change-page-size="changePageSize"
      />
    </div>

    <CardSecretBatchEditModal
      v-model="editModalOpen"
      :batch="editingBatch"
      @saved="handleBatchSaved"
    />
  </div>
</template>
