<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { Plus, Trash2 } from 'lucide-vue-next'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import type { AdminCouponDrawCampaign, AdminCouponDrawCampaignInput, AdminProduct, ApiResponse } from '@/api/types'
import ListPagination from '@/components/ListPagination.vue'
import TableSkeleton from '@/components/TableSkeleton.vue'
import { Button } from '@/components/ui/button'
import { Checkbox } from '@/components/ui/checkbox'
import { Dialog, DialogDescription, DialogHeader, DialogScrollContent, DialogTitle } from '@/components/ui/dialog'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Switch } from '@/components/ui/switch'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import { useAdminAuthStore } from '@/stores/auth'
import { formatDate, formatMoney, getLocalizedText, toRFC3339 } from '@/utils/format'

const { t } = useI18n()
const authStore = useAdminAuthStore()
const messageKey = 'admin.couponDrawCampaigns'
const maximumTierCount = 20
const maximumQuantity = 1000000
const maximumAmount = 999999.99
const defaultTiers = [
  { amount: 2, quantity: 80 },
  { amount: 3, quantity: 15 },
  { amount: 5, quantity: 5 },
]

type Campaign = AdminCouponDrawCampaign
type TierForm = {
  key: number
  amount: string | number
  quantity: string | number
  locked: boolean
}
type CampaignStatus = 'paused' | 'scheduled' | 'open' | 'ended' | 'soldOut'

const campaigns = ref<Campaign[]>([])
const pagination = ref<ApiResponse['pagination']>()
const loading = ref(true)
const listError = ref('')
const editorOpen = ref(false)
const editing = ref<Campaign | null>(null)
const saving = ref(false)
const formError = ref('')
const form = reactive({
  name: '',
  startsAt: '',
  endsAt: '',
  minAmount: 0 as string | number,
  isActive: false,
  scope: 'all' as 'all' | 'selected',
  productIDs: [] as number[],
  tiers: [] as TierForm[],
})

const productSearch = ref('')
const productResults = ref<AdminProduct[]>([])
const productNames = reactive(new Map<number, AdminProduct>())
const productPage = ref(1)
const productPages = ref(1)
const loadingProducts = ref(false)
const productError = ref('')
const canListProducts = computed(() => authStore.hasPermission('GET:/admin/products'))
let listRequest = 0
let productRequest = 0
let tierKey = 0
let searchedKeyword = ''

const loadCampaigns = async (page = pagination.value?.page ?? 1) => {
  const request = ++listRequest
  loading.value = true
  listError.value = ''
  try {
    const { data }: { data: ApiResponse<Campaign[]> } = await adminAPI.getCouponDrawCampaigns({ page, page_size: 20 })
    if (request !== listRequest) return
    campaigns.value = data.data || []
    pagination.value = data.pagination
  } catch (error) {
    if (request !== listRequest) return
    listError.value = error instanceof Error ? error.message : t(`${messageKey}.loadFailed`)
  } finally {
    if (request === listRequest) loading.value = false
  }
}

const loadProducts = async (page = 1) => {
  if (!canListProducts.value) return
  const request = ++productRequest
  loadingProducts.value = true
  productError.value = ''
  if (page === 1) {
    searchedKeyword = productSearch.value.trim()
    productResults.value = []
    productPage.value = 1
    productPages.value = 1
  }
  try {
    const { data }: { data: ApiResponse<AdminProduct[]> } = await adminAPI.getProducts({
      page,
      page_size: 30,
      search: searchedKeyword || undefined,
    })
    if (request !== productRequest) return
    const products = data.data || []
    productResults.value.push(...products)
    products.forEach((product) => productNames.set(product.id, product))
    productPage.value = page
    productPages.value = data.pagination?.total_page ?? 1
  } catch (error) {
    if (request !== productRequest) return
    productError.value = error instanceof Error ? error.message : t(`${messageKey}.productLoadFailed`)
  } finally {
    if (request === productRequest) loadingProducts.value = false
  }
}

const productLabel = (id: number) => {
  const product = productNames.get(id)
  const title = getLocalizedText(product?.title)
  return title ? `#${id} ${title}` : `#${id}`
}

const toggleProduct = (id: number, selected: boolean | 'indeterminate') => {
  if (selected === true) {
    if (!form.productIDs.includes(id)) form.productIDs.push(id)
  } else {
    form.productIDs = form.productIDs.filter((current) => current !== id)
  }
}

const toLocalInput = (raw?: string) => {
  if (!raw) return ''
  const date = new Date(raw)
  if (Number.isNaN(date.getTime())) return ''
  return new Date(date.getTime() - date.getTimezoneOffset() * 60_000).toISOString().slice(0, 16)
}

const editableTier = (amount: string | number, quantity: string | number, locked = false): TierForm => ({
  key: ++tierKey,
  amount,
  quantity,
  locked,
})

const openEditor = (campaign: Campaign | null) => {
  editing.value = campaign
  formError.value = ''
  const productIDs = campaign?.product_ids ?? []
  Object.assign(form, {
    name: campaign?.name ?? '',
    startsAt: toLocalInput(campaign?.starts_at),
    endsAt: toLocalInput(campaign?.ends_at),
    minAmount: campaign?.min_amount ?? 0,
    isActive: campaign?.is_active ?? false,
    scope: productIDs.length ? 'selected' : 'all',
    productIDs: [...productIDs],
    tiers: (campaign?.tiers ?? defaultTiers).map((tier) =>
      editableTier(tier.amount, tier.quantity, 'locked' in tier && tier.locked),
    ),
  })
  productRequest += 1
  productSearch.value = ''
  productResults.value = []
  loadingProducts.value = false
  productError.value = ''
  productPage.value = 1
  productPages.value = 1
  editorOpen.value = true
  if (productIDs.length) void loadProducts()
}

const changeScope = (value: unknown) => {
  if (value !== 'all' && value !== 'selected') return
  form.scope = value
  if (value === 'selected' && !productResults.value.length) void loadProducts()
}

const setEditorOpen = (open: boolean) => {
  if (!saving.value) editorOpen.value = open
}

const validAmount = (value: number, minimum: number) =>
  Number.isFinite(value) && value >= minimum && value <= maximumAmount &&
  Math.abs(value * 100 - Math.round(value * 100)) < 0.00001

const campaignPayload = (): AdminCouponDrawCampaignInput | null => {
  const name = form.name.trim()
  const startsAt = editing.value && form.startsAt === toLocalInput(editing.value.starts_at)
    ? editing.value.starts_at
    : toRFC3339(form.startsAt)
  const endsAt = editing.value && form.endsAt === toLocalInput(editing.value.ends_at)
    ? editing.value.ends_at
    : toRFC3339(form.endsAt)
  const minAmount = Number(form.minAmount)
  const productIDs = form.scope === 'selected' ? form.productIDs : []
  const tiers = form.tiers.map((tier) => ({ amount: Number(tier.amount), quantity: Number(tier.quantity) }))
  if (!name || Array.from(name).length > 100) formError.value = t(`${messageKey}.invalidName`)
  else if (!startsAt || !endsAt || Date.parse(startsAt) >= Date.parse(endsAt)) formError.value = t(`${messageKey}.invalidPeriod`)
  else if (!validAmount(minAmount, 0)) formError.value = t(`${messageKey}.invalidMinimum`)
  else if (form.scope === 'selected' && !productIDs.length) formError.value = t(`${messageKey}.productsRequired`)
  else if (!tiers.length || tiers.length > maximumTierCount || tiers.some((tier) =>
    !validAmount(tier.amount, 0.01) || !Number.isInteger(tier.quantity) || tier.quantity < 1 || tier.quantity > maximumQuantity
  )) formError.value = t(`${messageKey}.invalidTiers`)
  else if (new Set(tiers.map((tier) => tier.amount)).size !== tiers.length) formError.value = t(`${messageKey}.duplicateTiers`)
  else return {
    name,
    starts_at: startsAt,
    ends_at: endsAt,
    min_amount: minAmount,
    is_active: form.isActive,
    product_ids: productIDs,
    tiers,
  }
  return null
}

const saveCampaign = async () => {
  if (saving.value) return
  formError.value = ''
  const payload = campaignPayload()
  if (!payload) return
  saving.value = true
  try {
    if (editing.value) await adminAPI.updateCouponDrawCampaign(editing.value.id, payload)
    else await adminAPI.createCouponDrawCampaign(payload)
    const page = editing.value ? pagination.value?.page : 1
    editorOpen.value = false
    void loadCampaigns(page)
  } catch (error) {
    formError.value = error instanceof Error ? error.message : t(`${messageKey}.saveFailed`)
  } finally {
    saving.value = false
  }
}

const campaignStatus = (campaign: Campaign): CampaignStatus => {
  if (!campaign.is_active) return 'paused'
  const now = Date.now()
  if (Date.parse(campaign.starts_at) > now) return 'scheduled'
  if (Date.parse(campaign.ends_at) <= now) return 'ended'
  if (campaign.tiers.every((tier) => tier.remaining === 0)) return 'soldOut'
  return 'open'
}

onMounted(() => void loadCampaigns())
</script>

<template>
  <div class="space-y-4">
    <div class="flex flex-wrap items-center justify-between gap-3">
      <h1 class="text-2xl font-semibold">{{ t(`${messageKey}.title`) }}</h1>
      <div class="flex flex-wrap gap-2">
        <Button type="button" variant="outline" :disabled="loading" @click="loadCampaigns()">
          {{ t('admin.common.refresh') }}
        </Button>
        <Button
          v-if="authStore.hasPermission('POST:/admin/coupon-draw-campaigns')"
          type="button"
          @click="openEditor(null)"
        >
          <Plus class="size-4" aria-hidden="true" />
          {{ t(`${messageKey}.create`) }}
        </Button>
      </div>
    </div>

    <p v-if="listError" role="alert" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
      {{ listError }}
    </p>
    <div class="overflow-hidden rounded-xl border border-border bg-card" :aria-busy="loading">
      <TableSkeleton v-if="loading && !campaigns.length" :columns="5" :rows="3" />
      <Table v-else>
        <TableHeader>
          <TableRow>
            <TableHead>{{ t(`${messageKey}.name`) }}</TableHead>
            <TableHead>{{ t(`${messageKey}.period`) }}</TableHead>
            <TableHead>{{ t(`${messageKey}.tiers`) }}</TableHead>
            <TableHead>{{ t(`${messageKey}.status`) }}</TableHead>
            <TableHead class="text-right">{{ t(`${messageKey}.actions`) }}</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-if="!campaigns.length && !listError">
            <TableCell :colspan="5" class="py-10 text-center text-muted-foreground">{{ t(`${messageKey}.empty`) }}</TableCell>
          </TableRow>
          <TableRow v-for="campaign in campaigns" :key="campaign.id" class="align-top">
            <TableCell class="min-w-44 whitespace-normal">
              <div class="break-words font-medium">{{ campaign.name }}</div>
              <div class="mt-1 space-y-1 text-xs text-muted-foreground">
                <div>{{ campaign.product_ids?.length ? t(`${messageKey}.productCount`, { count: campaign.product_ids.length }) : t(`${messageKey}.allProducts`) }}</div>
                <div>{{ t(`${messageKey}.minimumSummary`, { amount: formatMoney(campaign.min_amount) }) }}</div>
              </div>
            </TableCell>
            <TableCell class="min-w-44 whitespace-nowrap text-xs">
              <div>{{ formatDate(campaign.starts_at) }}</div>
              <div class="mt-1 text-muted-foreground">{{ t(`${messageKey}.until`, { end: formatDate(campaign.ends_at) }) }}</div>
            </TableCell>
            <TableCell class="min-w-64">
              <dl class="space-y-1.5 text-xs">
                <div v-for="tier in campaign.tiers" :key="tier.id" class="flex flex-wrap gap-x-3 gap-y-1">
                  <dt class="font-medium tabular-nums">{{ t(`${messageKey}.faceValue`, { amount: formatMoney(tier.amount) }) }}</dt>
                  <dd class="text-muted-foreground">{{ t(`${messageKey}.remainingSummary`, { remaining: tier.remaining, quantity: tier.quantity }) }}</dd>
                  <dd class="text-muted-foreground">{{ t(`${messageKey}.usedSummary`, { count: tier.used_count }) }}</dd>
                </div>
              </dl>
            </TableCell>
            <TableCell class="whitespace-nowrap">
              <span
                class="inline-flex rounded-md border px-2 py-0.5 text-xs font-medium"
                :class="campaignStatus(campaign) === 'open' ? 'border-emerald-500/30 text-emerald-700 dark:text-emerald-400' : 'text-muted-foreground'"
              >
                {{ t(`${messageKey}.statuses.${campaignStatus(campaign)}`) }}
              </span>
            </TableCell>
            <TableCell class="text-right">
              <Button
                v-if="authStore.hasPermission(`PUT:/admin/coupon-draw-campaigns/${campaign.id}`)"
                type="button"
                size="sm"
                variant="outline"
                @click="openEditor(campaign)"
              >
                {{ t('admin.common.edit') }}
              </Button>
            </TableCell>
          </TableRow>
        </TableBody>
      </Table>
      <ListPagination
        v-if="pagination"
        :page="pagination.page"
        :total="pagination.total"
        :total-page="pagination.total_page"
        @change-page="loadCampaigns"
      />
    </div>

    <Dialog :open="editorOpen" @update:open="setEditorOpen">
      <DialogScrollContent class="w-[calc(100vw-1rem)] max-w-2xl p-4 sm:p-6" @interact-outside.prevent>
        <DialogHeader>
          <DialogTitle>{{ t(`${messageKey}.${editing ? 'edit' : 'create'}`) }}</DialogTitle>
          <DialogDescription>{{ t(`${messageKey}.scheduleHint`) }}</DialogDescription>
        </DialogHeader>
        <form @submit.prevent="saveCampaign">
          <fieldset :disabled="saving" class="space-y-4">
            <div class="grid gap-4 sm:grid-cols-2">
              <div class="space-y-1.5 sm:col-span-2">
                <Label for="coupon-draw-name">{{ t(`${messageKey}.name`) }}</Label>
                <Input id="coupon-draw-name" v-model="form.name" required maxlength="100" />
              </div>
              <div class="min-w-0 space-y-1.5">
                <Label for="coupon-draw-start">{{ t(`${messageKey}.startsAt`) }}</Label>
                <Input id="coupon-draw-start" v-model="form.startsAt" type="datetime-local" required />
              </div>
              <div class="min-w-0 space-y-1.5">
                <Label for="coupon-draw-end">{{ t(`${messageKey}.endsAt`) }}</Label>
                <Input id="coupon-draw-end" v-model="form.endsAt" type="datetime-local" required />
              </div>
              <div class="space-y-1.5">
                <Label for="coupon-draw-minimum">{{ t(`${messageKey}.minAmount`) }}</Label>
                <Input id="coupon-draw-minimum" v-model="form.minAmount" type="number" min="0" :max="maximumAmount" step="0.01" />
              </div>
              <div class="space-y-1.5">
                <Label for="coupon-draw-scope">{{ t(`${messageKey}.scope`) }}</Label>
                <Select :model-value="form.scope" :disabled="saving" @update:model-value="changeScope">
                  <SelectTrigger id="coupon-draw-scope"><SelectValue /></SelectTrigger>
                  <SelectContent>
                    <SelectItem value="all">{{ t(`${messageKey}.allProducts`) }}</SelectItem>
                    <SelectItem value="selected">{{ t(`${messageKey}.selectedProducts`) }}</SelectItem>
                  </SelectContent>
                </Select>
              </div>
            </div>
            <div v-if="form.scope === 'selected'" class="space-y-2 rounded-lg border p-3">
              <div v-if="form.productIDs.length" class="flex flex-wrap gap-1.5">
                <Button
                  v-for="id in form.productIDs" :key="id"
                  type="button" size="sm" variant="secondary" class="h-auto max-w-full whitespace-normal text-left"
                  :aria-label="t(`${messageKey}.removeProduct`, { product: productLabel(id) })"
                  @click="toggleProduct(id, false)"
                >
                  <span class="break-all">{{ productLabel(id) }}</span><span aria-hidden="true">×</span>
                </Button>
              </div>
              <template v-if="canListProducts">
                <div class="flex gap-2">
                  <Input
                    v-model="productSearch" type="search"
                    :placeholder="t(`${messageKey}.searchProducts`)"
                    :aria-label="t(`${messageKey}.searchProducts`)"
                    @keydown.enter.prevent="loadProducts()"
                  />
                  <Button type="button" variant="outline" :disabled="loadingProducts" @click="loadProducts()">{{ t('admin.common.search') }}</Button>
                </div>
                <div v-if="productResults.length" class="max-h-40 space-y-1 overflow-y-auto pr-2">
                  <div v-for="product in productResults" :key="product.id" class="flex items-center gap-2 py-1">
                    <Checkbox
                      :id="`coupon-draw-product-${product.id}`"
                      :model-value="form.productIDs.includes(product.id)"
                      @update:model-value="toggleProduct(product.id, $event)"
                    />
                    <Label :for="`coupon-draw-product-${product.id}`" class="min-w-0 break-words text-sm font-normal">
                      {{ productLabel(product.id) }}
                    </Label>
                  </div>
                </div>
                <p v-if="productError" role="alert" class="text-sm text-destructive">{{ productError }}</p>
                <p v-else-if="loadingProducts" role="status" class="text-sm text-muted-foreground">{{ t('admin.common.loading') }}</p>
                <p v-else-if="!productResults.length" class="text-sm text-muted-foreground">{{ t(`${messageKey}.noProducts`) }}</p>
                <Button
                  v-if="productPage < productPages" type="button" variant="outline" size="sm" :disabled="loadingProducts"
                  @click="loadProducts(productPage + 1)"
                >{{ t(`${messageKey}.moreProducts`) }}</Button>
              </template>
              <p v-else class="text-sm text-muted-foreground">{{ t(`${messageKey}.productPermission`) }}</p>
            </div>

            <fieldset class="space-y-2 rounded-lg border p-3">
              <legend class="px-1 text-sm font-medium">{{ t(`${messageKey}.tiers`) }}</legend>
              <p class="text-xs text-muted-foreground">{{ t(`${messageKey}.tierHint`) }}</p>
              <div v-for="(tier, index) in form.tiers" :key="tier.key" class="grid grid-cols-[1fr_1fr_auto] items-end gap-2">
                <div class="min-w-0 space-y-1.5">
                  <Label :for="`coupon-draw-tier-amount-${tier.key}`">{{ t(`${messageKey}.amount`) }}</Label>
                  <Input
                    :id="`coupon-draw-tier-amount-${tier.key}`" v-model="tier.amount"
                    type="number" min="0.01" :max="maximumAmount" step="0.01" required :disabled="tier.locked"
                    :title="tier.locked ? t(`${messageKey}.tierLocked`) : undefined"
                  />
                </div>
                <div class="min-w-0 space-y-1.5">
                  <Label :for="`coupon-draw-tier-quantity-${tier.key}`">{{ t(`${messageKey}.quantity`) }}</Label>
                  <Input
                    :id="`coupon-draw-tier-quantity-${tier.key}`" v-model="tier.quantity"
                    type="number" min="1" :max="maximumQuantity" step="1" required
                  />
                </div>
                <Button
                  type="button" variant="ghost" size="icon"
                  :disabled="form.tiers.length === 1 || tier.locked"
                  :aria-label="t(`${messageKey}.removeTier`, { number: index + 1 })"
                  @click="form.tiers.splice(index, 1)"
                ><Trash2 class="size-4" aria-hidden="true" /></Button>
              </div>
              <p v-if="form.tiers.some((tier) => tier.locked)" class="text-xs text-muted-foreground">{{ t(`${messageKey}.tierLocked`) }}</p>
              <Button
                type="button" variant="outline" size="sm" :disabled="form.tiers.length >= maximumTierCount"
                @click="form.tiers.push(editableTier('', ''))"
              >
                <Plus class="size-4" aria-hidden="true" />{{ t(`${messageKey}.addTier`) }}
              </Button>
            </fieldset>

            <div class="flex flex-wrap items-center gap-2">
              <Switch id="coupon-draw-active" v-model="form.isActive" :disabled="saving" />
              <Label for="coupon-draw-active">{{ t(`${messageKey}.enable`) }}</Label>
            </div>

            <p v-if="formError" role="alert" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
              {{ formError }}
            </p>
            <div class="flex flex-wrap justify-end gap-2">
              <Button type="button" variant="outline" @click="setEditorOpen(false)">{{ t('admin.common.cancel') }}</Button>
              <Button type="submit">{{ t(saving ? 'admin.common.loading' : 'admin.common.save') }}</Button>
            </div>
          </fieldset>
        </form>
      </DialogScrollContent>
    </Dialog>
  </div>
</template>
