<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import {
  RefreshCw,
  Upload,
  KeyRound,
  ListOrdered,
  Megaphone,
  Tickets,
  Wallet,
  WalletCards,
  Bell,
  SlidersHorizontal,
  ArrowRight,
  Copy,
  Check,
  AlertTriangle,
  Sparkles,
  PencilLine,
} from 'lucide-vue-next'
import { adminAPI } from '@/api/admin'
import type { AdminOrder, AdminProduct, AdminProductSKU } from '@/api/types'
import { Button } from '@/components/ui/button'
import { Card, CardContent } from '@/components/ui/card'
import { copyText } from '@/utils/clipboard'
import { formatDate, formatMoney, getLocalizedText } from '@/utils/format'
import { orderStatusClass, orderStatusLabel } from '@/utils/status'
import CardSecretBatchCreateModal from './admin/components/CardSecretBatchCreateModal.vue'

interface DashboardOverview {
  range: string
  currency?: string
  kpi: {
    orders_total: number
    paid_orders: number
    completed_orders: number
    pending_payment_orders: number
    processing_orders: number
    gmv_paid: string
    total_profit: string
    payment_success_rate: string
    auto_available_secrets: number
  }
}

const router = useRouter()
const { t } = useI18n()

const range = ref<'today' | '7d' | '30d'>('today')
const rangeOptions = [
  { value: 'today' as const, label: '今日实时' },
  { value: '7d' as const, label: '近 7 天' },
  { value: '30d' as const, label: '近 30 天' },
]

const loading = ref(false)
const overview = ref<DashboardOverview | null>(null)
const products = ref<AdminProduct[]>([])
const recentOrders = ref<AdminOrder[]>([])
const announcementEnabled = ref(false)
const announcementTitle = ref('')
const copiedOrderNo = ref('')

// Quick Import Card Secret Modal state
const showImportModal = ref(false)
const importTargetProduct = ref<AdminProduct | null>(null)
const importTargetSkuId = ref(0)

const isPlusProduct = (p: AdminProduct) => {
  const slug = String(p.slug || '').toLowerCase()
  const title = getLocalizedText(p.title).toLowerCase()
  return slug.includes('plus') || slug === 'gpt-a-coupon' || title.includes('plus')
}

const isProProduct = (p: AdminProduct) => {
  const slug = String(p.slug || '').toLowerCase()
  const title = getLocalizedText(p.title).toLowerCase()
  return slug.includes('pro') || title.includes('pro')
}

const activeProducts = computed(() => {
  const list = products.value.filter((p) => p.is_active)
  return [...list].sort((a, b) => {
    const score = (p: AdminProduct) => (isPlusProduct(p) ? 2 : isProProduct(p) ? 1 : 0)
    const diff = score(b) - score(a)
    if (diff !== 0) return diff
    return Number(b.sort_order || 0) - Number(a.sort_order || 0)
  })
})

const currency = computed(() => overview.value?.currency || 'CNY')

const resolveActiveSkus = (product: AdminProduct): AdminProductSKU[] => {
  const rows = Array.isArray(product.skus) ? product.skus : []
  return rows.filter((sku) => Boolean(sku?.is_active) && Number(sku?.id) > 0)
}

const openQuickImport = async (product: AdminProduct) => {
  let fullProduct = product
  if (!Array.isArray(product.skus) || product.skus.length === 0) {
    try {
      const res = await adminAPI.getProduct(product.id)
      if (res.data?.data) {
        fullProduct = res.data.data
      }
    } catch {
      // ignore, fallback
    }
  }
  const activeSkus = resolveActiveSkus(fullProduct)
  if (activeSkus.length > 1) {
    // Multiple SKUs: jump to card-secrets page with product preselected so admin can pick specific SKU
    router.push({ path: '/card-secrets', query: { product_id: String(product.id), import: '1' } })
    return
  }
  importTargetProduct.value = fullProduct
  importTargetSkuId.value = activeSkus.length === 1 ? Number(activeSkus[0]!.id) : 0
  showImportModal.value = true
}

const handleImportSuccess = async () => {
  await Promise.all([loadProducts(), loadOverview(true)])
}

const loadOverview = async (forceRefresh = false) => {
  try {
    const res = await adminAPI.getDashboardOverview({
      range: range.value,
      tz: Intl.DateTimeFormat().resolvedOptions().timeZone,
      ...(forceRefresh ? { force_refresh: true } : {}),
    })
    overview.value = (res.data?.data as unknown as DashboardOverview) || null
  } catch {
    // silent fallback
  }
}

const loadProducts = async () => {
  try {
    const res = await adminAPI.getProducts({ page: 1, page_size: 50 })
    products.value = Array.isArray(res.data?.data) ? res.data.data : []
  } catch {
    products.value = []
  }
}

const loadRecentOrders = async () => {
  try {
    const res = await adminAPI.getOrders({ page: 1, page_size: 8 })
    recentOrders.value = Array.isArray(res.data?.data) ? res.data.data : []
  } catch {
    recentOrders.value = []
  }
}

const loadAnnouncementStatus = async () => {
  try {
    const res = await adminAPI.getHomeAnnouncement()
    const d = res.data?.data as Record<string, any> | undefined
    if (d && typeof d === 'object') {
      announcementEnabled.value = d.enabled === true
      announcementTitle.value = String(d.title?.['zh-CN'] || '').trim()
    }
  } catch {
    announcementEnabled.value = false
  }
}

const refreshAll = async (forceRefresh = false) => {
  loading.value = true
  try {
    await Promise.all([
      loadOverview(forceRefresh),
      loadProducts(),
      loadRecentOrders(),
      loadAnnouncementStatus(),
    ])
  } finally {
    loading.value = false
  }
}

const switchRange = async (next: 'today' | '7d' | '30d') => {
  if (range.value === next) return
  range.value = next
  loading.value = true
  try {
    await loadOverview(false)
  } finally {
    loading.value = false
  }
}

const handleCopyOrder = async (orderNo: string) => {
  try {
    await copyText(orderNo)
    copiedOrderNo.value = orderNo
    setTimeout(() => {
      if (copiedOrderNo.value === orderNo) copiedOrderNo.value = ''
    }, 1500)
  } catch {}
}

const orderPrimaryTitle = (order: AdminOrder) => {
  const items = (order as any)?.items as Array<{ title?: Record<string, string>; quantity?: number }> | undefined
  if (!Array.isArray(items) || items.length === 0) return '-'
  const first = getLocalizedText(items[0]?.title || {}) || '商品'
  const qty = Number(items[0]?.quantity || 1)
  return qty > 1 ? `${first} ×${qty}` : first
}

const orderBuyerText = (order: AdminOrder) => {
  if (order.guest_email) return order.guest_email
  const userEmail = (order as any)?.user?.email
  if (userEmail) return String(userEmail)
  if (order.user_id) return `会员 #${order.user_id}`
  return '游客'
}

onMounted(() => {
  refreshAll(false)
})
</script>

<template>
  <div class="space-y-6">
    <!-- Header Bar -->
    <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <h1 class="text-2xl font-bold tracking-tight">Viva小铺 · 运营工作台</h1>
        <p class="mt-0.5 text-sm text-muted-foreground">
          主力商品卡密库存、一键补卡、实时订单与核心开关一屏掌控
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <div class="inline-flex rounded-lg border border-border bg-card p-1">
          <button
            v-for="opt in rangeOptions"
            :key="opt.value"
            type="button"
            class="rounded-md px-3 py-1 text-xs font-medium transition-colors"
            :class="
              range === opt.value
                ? 'bg-emerald-500/15 text-emerald-700 dark:text-emerald-300 font-semibold'
                : 'text-muted-foreground hover:text-foreground'
            "
            @click="switchRange(opt.value)"
          >
            {{ opt.label }}
          </button>
        </div>

        <Button variant="outline" size="sm" class="h-8 gap-1.5 text-xs" :disabled="loading" @click="refreshAll(true)">
          <RefreshCw class="h-3.5 w-3.5" :class="loading ? 'animate-spin' : ''" />
          刷新数据
        </Button>
      </div>
    </div>

    <!-- Section 1: Flagship Products Stock & 1-Click Card Import -->
    <div class="space-y-3">
      <div class="flex items-center justify-between">
        <h2 class="text-sm font-semibold text-foreground flex items-center gap-2">
          <Sparkles class="h-4 w-4 text-emerald-500" />
          在售商品库存 & 快捷补卡
        </h2>
        <RouterLink
          to="/products"
          class="inline-flex items-center gap-1 text-xs font-medium text-muted-foreground hover:text-foreground"
        >
          管理全部商品
          <ArrowRight class="h-3.5 w-3.5" />
        </RouterLink>
      </div>

      <div v-if="activeProducts.length === 0 && !loading" class="rounded-xl border border-dashed border-border bg-card p-6 text-center text-sm text-muted-foreground">
        暂无上架中的商品，可前往 <RouterLink to="/products" class="text-primary underline">商品列表</RouterLink> 上架。
      </div>

      <div v-else class="grid grid-cols-1 gap-4 md:grid-cols-2">
        <div
          v-for="product in activeProducts"
          :key="product.id"
          class="relative overflow-hidden rounded-2xl border bg-card p-5 shadow-xs transition-colors"
          :class="
            isPlusProduct(product)
              ? 'border-emerald-500/30 hover:border-emerald-500/50'
              : isProProduct(product)
                ? 'border-violet-500/30 hover:border-violet-500/50'
                : 'border-border'
          "
        >
          <!-- Top Accent Bar -->
          <div
            class="absolute inset-x-0 top-0 h-1"
            :class="
              isPlusProduct(product)
                ? 'bg-gradient-to-r from-emerald-500 via-teal-400 to-cyan-500'
                : isProProduct(product)
                  ? 'bg-gradient-to-r from-violet-500 via-fuchsia-500 to-amber-500'
                  : 'bg-primary/40'
            "
          />

          <div class="flex items-start justify-between gap-3">
            <div class="min-w-0">
              <div class="flex flex-wrap items-center gap-2">
                <span
                  v-if="isPlusProduct(product)"
                  class="inline-flex items-center rounded-md bg-emerald-500/12 px-2 py-0.5 text-[11px] font-bold text-emerald-700 dark:text-emerald-300"
                >
                  PLUS 主力
                </span>
                <span
                  v-else-if="isProProduct(product)"
                  class="inline-flex items-center rounded-md bg-violet-500/12 px-2 py-0.5 text-[11px] font-bold text-violet-700 dark:text-violet-300"
                >
                  PRO 旗舰
                </span>
                <h3 class="truncate text-base font-bold text-foreground">
                  {{ getLocalizedText(product.title) }}
                </h3>
              </div>
              <p class="mt-1 text-xs text-muted-foreground font-mono">
                售价 {{ formatMoney(product.price_amount, currency) }} · /products/{{ product.slug }}
              </p>
            </div>

            <!-- Stock Badge -->
            <span
              v-if="product.fulfillment_type === 'auto'"
              class="shrink-0 inline-flex items-center gap-1 rounded-full px-2.5 py-1 text-xs font-semibold"
              :class="
                product.auto_stock_available <= 0
                  ? 'bg-rose-500/12 text-rose-600 dark:text-rose-400'
                  : product.auto_stock_available <= 2
                    ? 'bg-amber-500/15 text-amber-700 dark:text-amber-300'
                    : 'bg-emerald-500/12 text-emerald-700 dark:text-emerald-300'
              "
            >
              <AlertTriangle v-if="product.auto_stock_available <= 2" class="h-3.5 w-3.5" />
              {{
                product.auto_stock_available <= 0
                  ? '已售罄 · 需补卡'
                  : product.auto_stock_available <= 2
                    ? '库存偏少'
                    : '自动发卡正常'
              }}
            </span>
          </div>

          <!-- Stock Metrics -->
          <div class="mt-4 grid grid-cols-3 gap-3 rounded-xl bg-muted/35 p-3">
            <div>
              <div class="text-[11px] text-muted-foreground">可用卡密</div>
              <div
                class="mt-0.5 font-mono text-2xl font-extrabold"
                :class="
                  product.auto_stock_available <= 0
                    ? 'text-rose-600 dark:text-rose-400'
                    : 'text-emerald-600 dark:text-emerald-400'
                "
              >
                {{ product.fulfillment_type === 'auto' ? product.auto_stock_available : product.manual_stock_total }}
              </div>
            </div>
            <div>
              <div class="text-[11px] text-muted-foreground">待付锁定</div>
              <div class="mt-0.5 font-mono text-lg font-semibold text-amber-600 dark:text-amber-400">
                {{ product.fulfillment_type === 'auto' ? product.auto_stock_locked : product.manual_stock_locked }}
              </div>
            </div>
            <div>
              <div class="text-[11px] text-muted-foreground">累计已售</div>
              <div class="mt-0.5 font-mono text-lg font-semibold text-foreground">
                {{ product.fulfillment_type === 'auto' ? product.auto_stock_sold : product.manual_stock_sold }}
              </div>
            </div>
          </div>

          <!-- Quick Buttons -->
          <div class="mt-4 flex flex-wrap items-center gap-2">
            <Button
              v-if="product.fulfillment_type === 'auto'"
              size="sm"
              class="h-8 gap-1.5 text-xs"
              @click="openQuickImport(product)"
            >
              <Upload class="h-3.5 w-3.5" />
              导入卡密
            </Button>
            <Button
              v-if="product.fulfillment_type === 'auto'"
              size="sm"
              variant="outline"
              class="h-8 gap-1.5 text-xs"
              as-child
            >
              <RouterLink :to="{ path: '/card-secrets', query: { product_id: String(product.id) } }">
                <KeyRound class="h-3.5 w-3.5" />
                库存明细
              </RouterLink>
            </Button>
            <Button size="sm" variant="ghost" class="h-8 gap-1 text-xs text-muted-foreground" as-child>
              <RouterLink :to="{ path: '/products', query: { product_id: String(product.id) } }">
                <PencilLine class="h-3.5 w-3.5" />
                改价 / 说明
              </RouterLink>
            </Button>
          </div>
        </div>
      </div>
    </div>

    <!-- Section 2: 4 Clean KPI Cards -->
    <div class="grid gap-3 grid-cols-2 lg:grid-cols-4">
      <Card class="border-border shadow-none">
        <CardContent class="p-4">
          <div class="text-xs font-medium text-muted-foreground">
            实收成交额 ({{ range === 'today' ? '今日' : range === '7d' ? '近7天' : '近30天' }})
          </div>
          <div class="mt-1.5 font-mono text-2xl font-bold tracking-tight text-foreground">
            {{ formatMoney(overview?.kpi?.gmv_paid || '0.00', currency) }}
          </div>
          <div class="mt-1 text-[11px] text-muted-foreground">
            预估毛利 {{ formatMoney(overview?.kpi?.total_profit || '0.00', currency) }}
          </div>
        </CardContent>
      </Card>

      <Card class="border-border shadow-none">
        <CardContent class="p-4">
          <div class="text-xs font-medium text-muted-foreground">已成交订单</div>
          <div class="mt-1.5 font-mono text-2xl font-bold tracking-tight text-emerald-600 dark:text-emerald-400">
            {{ overview?.kpi?.paid_orders ?? 0 }}
          </div>
          <div class="mt-1 text-[11px] text-muted-foreground">
            总下单 {{ overview?.kpi?.orders_total ?? 0 }} · 支付成功率 {{ overview?.kpi?.payment_success_rate || '0%' }}
          </div>
        </CardContent>
      </Card>

      <Card class="border-border shadow-none">
        <CardContent class="p-4">
          <div class="text-xs font-medium text-muted-foreground">待支付 / 处理中</div>
          <div class="mt-1.5 font-mono text-2xl font-bold tracking-tight text-amber-600 dark:text-amber-400">
            {{ (overview?.kpi?.pending_payment_orders ?? 0) + (overview?.kpi?.processing_orders ?? 0) }}
          </div>
          <div class="mt-1 text-[11px] text-muted-foreground">
            待支付 {{ overview?.kpi?.pending_payment_orders ?? 0 }} · 待交付 {{ overview?.kpi?.processing_orders ?? 0 }}
          </div>
        </CardContent>
      </Card>

      <Card class="border-border shadow-none">
        <CardContent class="p-4">
          <div class="text-xs font-medium text-muted-foreground">全站可用卡密总数</div>
          <div class="mt-1.5 font-mono text-2xl font-bold tracking-tight text-foreground">
            {{ overview?.kpi?.auto_available_secrets ?? 0 }}
          </div>
          <div class="mt-1 text-[11px] text-muted-foreground">
            <RouterLink to="/card-secrets" class="text-primary hover:underline">前往卡密库管理 →</RouterLink>
          </div>
        </CardContent>
      </Card>
    </div>

    <!-- Section 3: Recent Orders (Left 2/3) + High-Frequency Quick Shortcuts (Right 1/3) -->
    <div class="grid gap-6 lg:grid-cols-12">
      <!-- Recent Orders -->
      <div class="lg:col-span-8 rounded-2xl border border-border bg-card overflow-hidden">
        <div class="flex items-center justify-between border-b border-border px-5 py-3.5">
          <div class="flex items-center gap-2">
            <ListOrdered class="h-4 w-4 text-muted-foreground" />
            <h2 class="text-sm font-semibold">最新订单动态</h2>
          </div>
          <RouterLink
            to="/orders"
            class="inline-flex items-center gap-1 text-xs font-medium text-primary hover:underline"
          >
            全部订单列表
            <ArrowRight class="h-3.5 w-3.5" />
          </RouterLink>
        </div>

        <div v-if="recentOrders.length === 0" class="px-5 py-10 text-center text-sm text-muted-foreground">
          暂无订单记录
        </div>

        <div v-else class="divide-y divide-border">
          <div
            v-for="order in recentOrders"
            :key="order.id"
            class="flex flex-col gap-2 px-5 py-3 text-sm transition-colors hover:bg-muted/30 sm:flex-row sm:items-center sm:justify-between"
          >
            <div class="min-w-0 space-y-0.5">
              <div class="flex flex-wrap items-center gap-2">
                <RouterLink
                  :to="{ path: '/orders', query: { order_id: String(order.id) } }"
                  class="font-mono text-xs font-semibold text-foreground hover:text-primary hover:underline"
                >
                  {{ order.order_no }}
                </RouterLink>
                <button
                  type="button"
                  class="text-muted-foreground hover:text-foreground"
                  title="复制订单号"
                  @click="handleCopyOrder(order.order_no)"
                >
                  <Check v-if="copiedOrderNo === order.order_no" class="h-3.5 w-3.5 text-emerald-500" />
                  <Copy v-else class="h-3.5 w-3.5" />
                </button>
                <span
                  class="inline-flex items-center rounded-full border px-2 py-0.5 text-[11px] font-medium"
                  :class="orderStatusClass(order.status)"
                >
                  {{ orderStatusLabel(t, order.status) }}
                </span>
              </div>
              <div class="truncate text-xs text-muted-foreground">
                {{ orderPrimaryTitle(order) }} · {{ orderBuyerText(order) }}
              </div>
            </div>

            <div class="flex items-center justify-between gap-4 sm:justify-end shrink-0">
              <span class="font-mono text-sm font-bold text-foreground">
                {{ formatMoney((order as any).total_amount ?? order.original_amount, order.currency || currency) }}
              </span>
              <span class="text-xs text-muted-foreground font-mono">
                {{ formatDate((order as any).created_at) }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Quick Operations Panel -->
      <div class="lg:col-span-4 space-y-3">
        <div class="rounded-2xl border border-border bg-card p-4 space-y-3">
          <h2 class="text-sm font-semibold text-foreground px-1">常用运营配置</h2>

          <RouterLink
            to="/card-secret-profits"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-emerald-500/40 hover:bg-emerald-500/5"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-emerald-500/12 text-emerald-600 dark:text-emerald-400">
                <Wallet class="h-4 w-4" />
              </div>
              <div>
                <div class="text-sm font-medium text-foreground">批次利润 & 小金库</div>
                <div class="text-xs text-muted-foreground">批次成本毛利核算与小金库同步</div>
              </div>
            </div>
            <ArrowRight class="h-4 w-4 text-muted-foreground" />
          </RouterLink>

          <RouterLink
            to="/home-announcement"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-emerald-500/40 hover:bg-emerald-500/5"
          >
            <div class="flex items-center gap-3 min-w-0">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-emerald-500/12 text-emerald-600 dark:text-emerald-400">
                <Megaphone class="h-4 w-4" />
              </div>
              <div class="min-w-0">
                <div class="text-sm font-medium text-foreground">首页弹窗公告</div>
                <div class="truncate text-xs text-muted-foreground">
                  {{ announcementEnabled ? (announcementTitle || '弹窗公告开启中') : '当前未开启弹窗' }}
                </div>
              </div>
            </div>
            <span
              class="shrink-0 rounded-full px-2 py-0.5 text-[11px] font-semibold"
              :class="
                announcementEnabled
                  ? 'bg-emerald-500/15 text-emerald-700 dark:text-emerald-300'
                  : 'bg-muted text-muted-foreground'
              "
            >
              {{ announcementEnabled ? '已开启' : '已关闭' }}
            </span>
          </RouterLink>

          <RouterLink
            to="/coupon-draw-campaigns"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-primary/40 hover:bg-muted/50"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-violet-500/12 text-violet-600 dark:text-violet-400">
                <Tickets class="h-4 w-4" />
              </div>
              <div>
                <div class="text-sm font-medium text-foreground">抽奖券活动</div>
                <div class="text-xs text-muted-foreground">下单前立减抽奖概率与券池</div>
              </div>
            </div>
            <ArrowRight class="h-4 w-4 text-muted-foreground" />
          </RouterLink>

          <RouterLink
            to="/payment-channels"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-primary/40 hover:bg-muted/50"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-sky-500/12 text-sky-600 dark:text-sky-400">
                <WalletCards class="h-4 w-4" />
              </div>
              <div>
                <div class="text-sm font-medium text-foreground">支付渠道 (KPay)</div>
                <div class="text-xs text-muted-foreground">扫码 / 跳转模式与收款密钥</div>
              </div>
            </div>
            <ArrowRight class="h-4 w-4 text-muted-foreground" />
          </RouterLink>

          <RouterLink
            to="/settings/notifications"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-primary/40 hover:bg-muted/50"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-amber-500/12 text-amber-600 dark:text-amber-400">
                <Bell class="h-4 w-4" />
              </div>
              <div>
                <div class="text-sm font-medium text-foreground">邮件 & TG 机器人通知</div>
                <div class="text-xs text-muted-foreground">新订单付款与异常告警推送</div>
              </div>
            </div>
            <ArrowRight class="h-4 w-4 text-muted-foreground" />
          </RouterLink>

          <RouterLink
            to="/settings"
            class="flex items-center justify-between rounded-xl border border-border bg-muted/20 p-3 transition-colors hover:border-primary/40 hover:bg-muted/50"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-teal-500/12 text-teal-600 dark:text-teal-400">
                <SlidersHorizontal class="h-4 w-4" />
              </div>
              <div>
                <div class="text-sm font-medium text-foreground">核销前缀 & SMTP 发信</div>
                <div class="text-xs text-muted-foreground">ZERO/0 直充网址、邮箱验证码</div>
              </div>
            </div>
            <ArrowRight class="h-4 w-4 text-muted-foreground" />
          </RouterLink>
        </div>
      </div>
    </div>

    <!-- Direct Card Import Modal right on Dashboard -->
    <CardSecretBatchCreateModal
      v-if="importTargetProduct"
      v-model="showImportModal"
      :product-id="importTargetProduct.id"
      :sku-id="importTargetSkuId"
      :product-name="getLocalizedText(importTargetProduct.title)"
      @success="handleImportSuccess"
    />
  </div>
</template>
