<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import type {
  AdminCardSecretBatch,
  AdminCardSecretBatchProfitOverview,
  AdminPaymentChannel,
  AdminProduct,
} from '@/api/types'
import { Button } from '@/components/ui/button'
import { Dialog, DialogContent, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Input } from '@/components/ui/input'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Switch } from '@/components/ui/switch'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import TableSkeleton from '@/components/TableSkeleton.vue'
import ListPagination from '@/components/ListPagination.vue'
import { formatDate, getLocalizedText } from '@/utils/format'
import { notifyError, notifySuccess } from '@/utils/notify'
import CardSecretBatchEditModal from './components/CardSecretBatchEditModal.vue'

const { t } = useI18n()

const loading = ref(false)
const feeModalOpen = ref(false)
const feeSaving = ref(false)
const feeRateInput = ref('0.00')
const channelFeeRateInputs = ref<Record<string, string>>({})
const paymentChannels = ref<AdminPaymentChannel[]>([])

const vaultModalOpen = ref(false)
const vaultSaving = ref(false)
const syncingBatchId = ref<number | null>(null)
const vaultForm = reactive({
  enabled: false,
  endpointUrl: 'https://vault.bfsmlt.com/api/integrations/viva/batch-profit',
  apiToken: '',
  hasApiToken: false,
  subCategory: 'Viva小铺',
  account: '微信支付',
})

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
  platform_fee_rate: '0.00',
  effective_fee_rate: '0.00',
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

const configuredChannelCount = computed(() =>
  Object.values(channelFeeRateInputs.value).filter((val) => String(val ?? '').trim() !== '').length
)

const feeButtonSummary = computed(() => {
  const parts = [t('admin.cardSecretProfits.feeModal.defaultShort', { rate: feeRateInput.value || '0.00' })]
  if (configuredChannelCount.value > 0) {
    parts.push(t('admin.cardSecretProfits.feeModal.configuredCount', { count: configuredChannelCount.value }))
  }
  return parts.join(' · ')
})

const overviewDisplayFeeRate = computed(() => {
  const eff = overview.value.effective_fee_rate
  if (eff !== undefined && eff !== null && String(eff).trim() !== '') {
    return String(eff)
  }
  return String(overview.value.platform_fee_rate ?? feeRateInput.value ?? '0.00')
})

const orphanChannelIds = computed(() => {
  const known = new Set(paymentChannels.value.map((ch) => String(ch.id)))
  return Object.keys(channelFeeRateInputs.value)
    .filter((id) => !known.has(id) && String(channelFeeRateInputs.value[id] ?? '').trim() !== '')
    .sort((a, b) => Number(a) - Number(b))
})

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

const loadPaymentChannels = async () => {
  try {
    const res = await adminAPI.getPaymentChannels({ page: 1, page_size: 200 })
    const list = Array.isArray(res.data?.data) ? res.data.data : []
    paymentChannels.value = list
  } catch {
    paymentChannels.value = []
  }
}

const loadFeeSetting = async () => {
  try {
    const res = await adminAPI.getCardSecretBatchProfitSettings()
    const data = res.data?.data || {}
    const rate = data.platform_fee_rate
    if (rate !== undefined && rate !== null && String(rate).trim() !== '') {
      feeRateInput.value = String(rate)
    }
    const rawChannelRates = data.channel_fee_rates && typeof data.channel_fee_rates === 'object'
      ? data.channel_fee_rates
      : {}
    const normalized: Record<string, string> = {}
    for (const [k, v] of Object.entries(rawChannelRates)) {
      if (v !== undefined && v !== null && String(v).trim() !== '') {
        normalized[String(k)] = String(v)
      }
    }
    channelFeeRateInputs.value = normalized
    vaultForm.enabled = Boolean(data.vault_sync_enabled)
    if (data.vault_endpoint_url) {
      vaultForm.endpointUrl = String(data.vault_endpoint_url)
    }
    vaultForm.hasApiToken = Boolean(data.has_vault_api_token)
    vaultForm.apiToken = ''
    if (data.vault_sub_category) {
      vaultForm.subCategory = String(data.vault_sub_category)
    }
    if (data.vault_account) {
      vaultForm.account = String(data.vault_account)
    }
  } catch {
    // fallback defaults
  }
}

const saveVaultSetting = async () => {
  vaultSaving.value = true
  try {
    const payload: Record<string, unknown> = {
      vault_sync_enabled: vaultForm.enabled,
      vault_endpoint_url: vaultForm.endpointUrl.trim(),
      vault_sub_category: vaultForm.subCategory.trim(),
      vault_account: vaultForm.account.trim(),
    }
    if (vaultForm.apiToken.trim()) {
      payload.vault_api_token = vaultForm.apiToken.trim()
    }
    const res = await adminAPI.updateCardSecretBatchProfitSettings(payload)
    const data = res.data?.data || {}
    vaultForm.enabled = Boolean(data.vault_sync_enabled)
    vaultForm.endpointUrl = String(data.vault_endpoint_url || vaultForm.endpointUrl)
    vaultForm.hasApiToken = Boolean(data.has_vault_api_token)
    vaultForm.apiToken = ''
    vaultForm.subCategory = String(data.vault_sub_category || 'Viva小铺')
    vaultForm.account = String(data.vault_account || '微信支付')
    vaultModalOpen.value = false
    notifySuccess('小金库同步配置已保存')
  } catch (err: any) {
    notifyError(err?.response?.data?.message || err?.message || '保存小金库同步配置失败')
  } finally {
    vaultSaving.value = false
  }
}

const isVaultAmountChanged = (batch: AdminCardSecretBatch) => {
  if (!batch.vault_synced_at || batch.vault_synced_amount === undefined || batch.vault_synced_amount === null) {
    return false
  }
  const synced = Number(batch.vault_synced_amount)
  const current = Number(batch.real_profit ?? 0)
  return Number.isFinite(synced) && Number.isFinite(current) && Math.abs(synced - current) >= 0.005
}

const syncBatchToVault = async (batch: AdminCardSecretBatch) => {
  if (syncingBatchId.value !== null) return
  syncingBatchId.value = batch.id
  try {
    const res = await adminAPI.syncCardSecretBatchToVault(batch.id)
    const result = res.data?.data
    if (result?.summary) {
      const idx = batches.value.findIndex((item) => item.id === batch.id)
      if (idx >= 0) {
        batches.value[idx] = result.summary
      }
    } else {
      await fetchProfits(pagination.value.page)
    }
    if (result?.action === 'skipped') {
      notifyError(result.reason || '当前批次真实净利润 ≤ 0，未入账')
    } else if (result?.action === 'updated') {
      notifySuccess(`已更新小金库副业记录（¥${result.amount}）`)
    } else {
      notifySuccess(`已同步到小金库副业（¥${result?.amount ?? batch.real_profit}）`)
    }
  } catch (err: any) {
    notifyError(err?.response?.data?.message || err?.message || '同步到小金库失败')
    await fetchProfits(pagination.value.page)
  } finally {
    syncingBatchId.value = null
  }
}

const openFeeModal = async () => {
  feeModalOpen.value = true
  await Promise.all([loadPaymentChannels(), loadFeeSetting()])
}

const setChannelRate = (channelId: string | number, value: string) => {
  const key = String(channelId)
  channelFeeRateInputs.value = {
    ...channelFeeRateInputs.value,
    [key]: value,
  }
}

const saveFeeSetting = async () => {
  const parsed = Number(feeRateInput.value)
  if (!Number.isFinite(parsed) || parsed < 0 || parsed > 100) {
    notifyError(t('admin.cardSecretProfits.errors.invalidFeeRate'))
    return
  }
  const channelRatesPayload: Record<string, string> = {}
  for (const [channelId, rawVal] of Object.entries(channelFeeRateInputs.value)) {
    const trimmed = String(rawVal ?? '').trim()
    if (trimmed === '') {
      continue
    }
    const chParsed = Number(trimmed)
    if (!Number.isFinite(chParsed) || chParsed < 0 || chParsed > 100) {
      notifyError(t('admin.cardSecretProfits.errors.invalidFeeRate'))
      return
    }
    channelRatesPayload[channelId] = chParsed.toFixed(2)
  }
  feeSaving.value = true
  try {
    const res = await adminAPI.updateCardSecretBatchProfitSettings({
      platform_fee_rate: parsed.toFixed(2),
      channel_fee_rates: channelRatesPayload,
    })
    const data = res.data?.data || {}
    feeRateInput.value = String(data.platform_fee_rate ?? parsed.toFixed(2))
    const savedChannelRates: Record<string, string> = {}
    if (data.channel_fee_rates && typeof data.channel_fee_rates === 'object') {
      for (const [k, v] of Object.entries(data.channel_fee_rates)) {
        if (v !== undefined && v !== null && String(v).trim() !== '') {
          savedChannelRates[String(k)] = String(v)
        }
      }
    }
    channelFeeRateInputs.value = savedChannelRates
    feeModalOpen.value = false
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
  await Promise.all([loadProducts(), loadPaymentChannels(), loadFeeSetting(), fetchProfits(1)])
})
</script>

<template>
  <div class="space-y-6">
    <div class="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
      <div>
        <h1 class="text-2xl font-semibold">{{ t('admin.cardSecretProfits.title') }}</h1>
        <p class="mt-1 text-sm text-muted-foreground">{{ t('admin.cardSecretProfits.subtitle') }}</p>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <Button size="sm" variant="outline" class="h-10 gap-2 rounded-xl" @click="vaultModalOpen = true">
          <span
            class="h-2 w-2 rounded-full"
            :class="vaultForm.enabled && vaultForm.hasApiToken ? 'bg-emerald-500' : vaultForm.hasApiToken ? 'bg-amber-500' : 'bg-muted-foreground/40'"
          />
          <span>小金库同步</span>
          <span class="text-xs text-muted-foreground">
            {{ vaultForm.enabled && vaultForm.hasApiToken ? '自动已开' : vaultForm.hasApiToken ? '仅手动' : '未配置' }}
          </span>
        </Button>
        <Button size="sm" variant="outline" class="h-10 gap-2 rounded-xl" @click="openFeeModal">
          <span>{{ t('admin.cardSecretProfits.feeRateLabel') }}</span>
          <span class="font-mono text-xs text-muted-foreground">{{ feeButtonSummary }}</span>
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
          {{ t('admin.cardSecretProfits.overview.platformFee', { rate: overviewDisplayFeeRate }) }}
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
                <div :class="Number(batch.platform_fee_amount ?? 0) === 0 ? 'text-muted-foreground' : 'text-foreground'">
                  {{ formatAmount(batch.platform_fee_amount, batch.currency) }}
                </div>
                <div class="text-muted-foreground">{{ batch.platform_fee_rate ?? feeRateInput }}%</div>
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
                  <span
                    v-if="batch.vault_synced_at && isVaultAmountChanged(batch)"
                    class="inline-flex w-fit rounded-full border border-amber-200 bg-amber-50 px-2 py-0.5 text-[11px] font-medium text-amber-700"
                    :title="`上次同步时间：${formatDate(batch.vault_synced_at)}`"
                  >
                    小金库待更新（已记 ¥{{ batch.vault_synced_amount }}）
                  </span>
                  <span
                    v-else-if="batch.vault_synced_at"
                    class="inline-flex w-fit rounded-full border border-sky-200 bg-sky-50 px-2 py-0.5 text-[11px] font-medium text-sky-700"
                    :title="`上次同步时间：${formatDate(batch.vault_synced_at)}`"
                  >
                    已入小金库 ¥{{ batch.vault_synced_amount ?? batch.real_profit }}
                  </span>
                  <span
                    v-if="batch.vault_sync_error"
                    class="inline-flex w-fit max-w-[160px] truncate rounded-full border border-destructive/30 bg-destructive/10 px-2 py-0.5 text-[11px] font-medium text-destructive"
                    :title="batch.vault_sync_error"
                  >
                    同步失败
                  </span>
                </div>
              </TableCell>
              <TableCell class="text-right">
                <div class="flex justify-end gap-2">
                  <Button
                    size="sm"
                    :variant="batch.vault_synced_at && !isVaultAmountChanged(batch) ? 'ghost' : 'secondary'"
                    :disabled="syncingBatchId === batch.id"
                    @click="syncBatchToVault(batch)"
                  >
                    {{
                      syncingBatchId === batch.id
                        ? '同步中...'
                        : batch.vault_synced_at
                          ? '更新小金库'
                          : '同步小金库'
                    }}
                  </Button>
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

    <Dialog v-model:open="feeModalOpen">
      <DialogContent class="sm:max-w-xl">
        <DialogHeader>
          <DialogTitle>{{ t('admin.cardSecretProfits.feeModal.title') }}</DialogTitle>
        </DialogHeader>
        <div class="space-y-4 py-2">
          <p class="rounded-lg border border-border/80 bg-muted/30 px-3 py-2 text-xs leading-relaxed text-muted-foreground">
            {{ t('admin.cardSecretProfits.feeModal.description') }}
          </p>

          <div class="space-y-1.5 rounded-lg border border-border p-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <p class="text-sm font-medium text-foreground">{{ t('admin.cardSecretProfits.feeModal.defaultRateLabel') }}</p>
                <p class="text-xs text-muted-foreground">{{ t('admin.cardSecretProfits.feeModal.defaultRateHint') }}</p>
              </div>
              <div class="flex items-center gap-1.5">
                <Input
                  v-model="feeRateInput"
                  type="number"
                  min="0"
                  max="100"
                  step="0.01"
                  class="h-8 w-24 text-right font-mono text-sm"
                />
                <span class="text-xs text-muted-foreground">%</span>
                <Button size="sm" variant="ghost" class="h-8 px-2 text-xs" @click="feeRateInput = '0.00'">
                  {{ t('admin.cardSecretProfits.feeModal.setZero') }}
                </Button>
              </div>
            </div>
          </div>

          <div class="space-y-2">
            <p class="text-xs font-medium text-muted-foreground">{{ t('admin.cardSecretProfits.feeModal.channelsTitle') }}</p>
            <div v-if="paymentChannels.length === 0 && orphanChannelIds.length === 0" class="rounded-lg border border-dashed border-border p-4 text-center text-xs text-muted-foreground">
              {{ t('admin.cardSecretProfits.feeModal.channelsEmpty') }}
            </div>
            <div v-else class="max-h-72 space-y-2 overflow-y-auto pr-1">
              <div
                v-for="ch in paymentChannels"
                :key="ch.id"
                class="flex flex-wrap items-center justify-between gap-2 rounded-lg border border-border bg-card px-3 py-2.5"
              >
                <div class="min-w-0 flex-1">
                  <div class="flex flex-wrap items-center gap-1.5">
                    <span class="truncate text-sm font-medium text-foreground">{{ ch.name }}</span>
                    <span
                      class="rounded-full px-1.5 py-0.5 text-[10px] font-medium"
                      :class="ch.is_active ? 'border border-emerald-200 bg-emerald-50 text-emerald-700' : 'border border-border bg-muted text-muted-foreground'"
                    >
                      {{ ch.is_active ? t('admin.cardSecretProfits.feeModal.channelActive') : t('admin.cardSecretProfits.feeModal.channelInactive') }}
                    </span>
                  </div>
                  <div class="mt-0.5 text-[11px] text-muted-foreground">
                    #{{ ch.id }} · {{ ch.provider_type }} / {{ ch.channel_type }}
                  </div>
                </div>
                <div class="flex items-center gap-1.5">
                  <Input
                    :model-value="channelFeeRateInputs[String(ch.id)] ?? ''"
                    type="number"
                    min="0"
                    max="100"
                    step="0.01"
                    :placeholder="t('admin.cardSecretProfits.feeModal.followDefaultPlaceholder', { rate: feeRateInput || '0.00' })"
                    class="h-8 w-32 text-right font-mono text-xs"
                    @update:model-value="setChannelRate(ch.id, String($event ?? ''))"
                  />
                  <span class="text-xs text-muted-foreground">%</span>
                  <Button size="sm" variant="ghost" class="h-8 px-2 text-xs" @click="setChannelRate(ch.id, '0.00')">
                    {{ t('admin.cardSecretProfits.feeModal.setZero') }}
                  </Button>
                  <Button
                    v-if="(channelFeeRateInputs[String(ch.id)] ?? '').trim() !== ''"
                    size="sm"
                    variant="ghost"
                    class="h-8 px-2 text-xs text-muted-foreground"
                    @click="setChannelRate(ch.id, '')"
                  >
                    {{ t('admin.cardSecretProfits.feeModal.useDefault') }}
                  </Button>
                </div>
              </div>

              <div
                v-for="orphanId in orphanChannelIds"
                :key="orphanId"
                class="flex flex-wrap items-center justify-between gap-2 rounded-lg border border-dashed border-border bg-muted/20 px-3 py-2.5"
              >
                <div class="min-w-0 flex-1 text-sm text-muted-foreground">
                  {{ t('admin.cardSecretProfits.feeModal.channelDeleted', { id: orphanId }) }}
                </div>
                <div class="flex items-center gap-1.5">
                  <Input
                    :model-value="channelFeeRateInputs[orphanId] ?? ''"
                    type="number"
                    min="0"
                    max="100"
                    step="0.01"
                    class="h-8 w-28 text-right font-mono text-xs"
                    @update:model-value="setChannelRate(orphanId, String($event ?? ''))"
                  />
                  <span class="text-xs text-muted-foreground">%</span>
                  <Button size="sm" variant="ghost" class="h-8 px-2 text-xs text-muted-foreground" @click="setChannelRate(orphanId, '')">
                    {{ t('admin.cardSecretProfits.feeModal.useDefault') }}
                  </Button>
                </div>
              </div>
            </div>
          </div>
        </div>
        <DialogFooter>
          <Button variant="outline" @click="feeModalOpen = false">{{ t('admin.common.cancel') }}</Button>
          <Button :disabled="feeSaving" @click="saveFeeSetting">
            {{ feeSaving ? t('admin.common.saving') : t('admin.common.save') }}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>

    <Dialog v-model:open="vaultModalOpen">
      <DialogContent class="sm:max-w-lg">
        <DialogHeader>
          <DialogTitle>小金库副业同步设置</DialogTitle>
        </DialogHeader>
        <div class="space-y-4 py-2">
          <div class="flex items-center justify-between rounded-lg border border-border p-3">
            <div>
              <p class="text-sm font-medium text-foreground">批次售罄自动同步</p>
              <p class="text-xs text-muted-foreground">
                新售罄且真实净利润大于 0 的批次自动记入小金库「副业」；历史批次仅手动同步。
              </p>
            </div>
            <Switch :model-value="vaultForm.enabled" @update:model-value="vaultForm.enabled = Boolean($event)" />
          </div>

          <div class="space-y-1.5">
            <label class="text-xs font-medium text-muted-foreground">同步接口地址（Endpoint URL）</label>
            <Input v-model="vaultForm.endpointUrl" placeholder="https://vault.bfsmlt.com/api/integrations/viva/batch-profit" />
          </div>

          <div class="space-y-1.5">
            <label class="text-xs font-medium text-muted-foreground">
              集成 API Token
              <span v-if="vaultForm.hasApiToken" class="ml-1 text-emerald-600">（已配置，留空保持不变）</span>
            </label>
            <Input
              v-model="vaultForm.apiToken"
              type="password"
              autocomplete="new-password"
              :placeholder="vaultForm.hasApiToken ? '已配置，如需更换请粘贴新 Token' : '粘贴小金库 VAULT_INTEGRATION_TOKEN'"
            />
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div class="space-y-1.5">
              <label class="text-xs font-medium text-muted-foreground">副业子分类</label>
              <Input v-model="vaultForm.subCategory" placeholder="Viva小铺" />
            </div>
            <div class="space-y-1.5">
              <label class="text-xs font-medium text-muted-foreground">入账账户</label>
              <Input v-model="vaultForm.account" placeholder="微信支付" />
            </div>
          </div>
        </div>
        <DialogFooter>
          <Button variant="outline" @click="vaultModalOpen = false">{{ t('admin.common.cancel') }}</Button>
          <Button :disabled="vaultSaving" @click="saveVaultSetting">
            {{ vaultSaving ? t('admin.common.saving') : t('admin.common.save') }}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  </div>
</template>
