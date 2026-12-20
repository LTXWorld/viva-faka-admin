<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute, RouterView, RouterLink } from 'vue-router'
import {
  LayoutDashboard,
  LogOut,
  Boxes,
  KeyRound,
  ListOrdered,
  Wallet,
  WalletCards,
  ReceiptText,
  UserRound,
  Ticket,
  Tickets,
  SlidersHorizontal,
  ChevronDown,
  ChevronRight,
  ChevronsLeft,
  ChevronsRight,
  Sun,
  Moon,
  Lock,
  Bot,
  Bell,
  ImageIcon,
  FolderTree,
  Megaphone,
  ExternalLink,
  Menu,
  Wrench,
} from 'lucide-vue-next'
import { Button } from '@/components/ui/button'
import { Sheet, SheetContent, SheetTitle } from '@/components/ui/sheet'
import { useAdminAuthStore } from '@/stores/auth'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import { applySiteIcon } from '@/utils/favicon'
import { adminHref } from '@/utils/adminPath'

interface NavItem {
  label: string
  to: string
  icon: any
  permission?: string
  matchPaths?: string[]
  badge?: string
}

interface NavSection {
  id: string
  label: string
  items: NavItem[]
}

const SIDEBAR_COLLAPSED_STORAGE_KEY = 'admin_sidebar_collapsed'
const LOW_FREQ_EXPANDED_STORAGE_KEY = 'viva_admin_low_freq_expanded'
const SIDEBAR_AUTO_COLLAPSE_WIDTH = 1280

const { locale } = useI18n()
const route = useRoute()
const authStore = useAdminAuthStore()
const isDark = ref(false)
const appVersion = ref('')
const siteUrl = ref('/')
const siteName = ref('Viva小铺')
const mobileNavOpen = ref(false)
const sidebarCollapsed = ref(false)
const sidebarUserToggled = ref(false)
const lowFreqExpanded = ref(false)

watch(
  () => route.path,
  () => {
    mobileNavOpen.value = false
  },
)

const primarySections = computed<NavSection[]>(() => {
  const sections: NavSection[] = [
    {
      id: 'core',
      label: '日常高频',
      items: [
        {
          label: '运营工作台',
          to: '/',
          icon: LayoutDashboard,
        },
        {
          label: '订单列表',
          to: '/orders',
          icon: ListOrdered,
          permission: 'GET:/admin/orders',
        },
        {
          label: '卡密库存 & 导卡',
          to: '/card-secrets',
          icon: KeyRound,
          permission: 'GET:/admin/card-secrets',
          matchPaths: ['/card-secrets', '/card-secret-imports', '/card-secret-exports'],
        },
        {
          label: '批次利润 & 小金库',
          to: '/card-secret-profits',
          icon: Wallet,
          permission: 'GET:/admin/card-secrets/batch-profits',
        },
        {
          label: '商品列表',
          to: '/products',
          icon: Boxes,
          permission: 'GET:/admin/products',
        },
        {
          label: '首页弹窗公告',
          to: '/home-announcement',
          icon: Megaphone,
          permission: 'GET:/admin/settings',
        },
      ],
    },
    {
      id: 'marketing-payment',
      label: '营销与收款',
      items: [
        {
          label: '抽奖券活动',
          to: '/coupon-draw-campaigns',
          icon: Tickets,
          permission: 'GET:/admin/coupon-draw-campaigns',
        },
        {
          label: '优惠券池',
          to: '/coupons',
          icon: Ticket,
          permission: 'GET:/admin/coupons',
        },
        {
          label: '支付渠道配置',
          to: '/payment-channels',
          icon: WalletCards,
          permission: 'GET:/admin/payment-channels',
        },
      ],
    },
    {
      id: 'system',
      label: '通知与系统',
      items: [
        {
          label: '邮件 & TG 通知',
          to: '/settings/notifications',
          icon: Bell,
          permission: 'GET:/admin/settings/notification-center',
        },
        {
          label: '站点与发信设置',
          to: '/settings',
          icon: SlidersHorizontal,
          permission: 'GET:/admin/settings',
          matchPaths: ['/settings'],
        },
        {
          label: '账号与安全',
          to: '/security',
          icon: Lock,
        },
      ],
    },
  ]

  return sections
    .map((section) => ({
      ...section,
      items: section.items.filter((item) => authStore.hasPermission(item.permission)),
    }))
    .filter((section) => section.items.length > 0)
})

const lowFreqItems = computed<NavItem[]>(() => {
  const items: NavItem[] = [
    {
      label: '注册用户列表',
      to: '/users',
      icon: UserRound,
      permission: 'GET:/admin/users',
    },
    {
      label: '支付流水记录',
      to: '/payments',
      icon: ReceiptText,
      permission: 'GET:/admin/payments',
    },
    {
      label: 'TG 机器人连接',
      to: '/telegram-bot/settings',
      icon: Bot,
      permission: 'GET:/admin/settings/telegram-bot',
      matchPaths: ['/telegram-bot'],
    },
    {
      label: '商品分类管理',
      to: '/categories',
      icon: FolderTree,
      permission: 'GET:/admin/categories',
    },
    {
      label: '图片素材库',
      to: '/media',
      icon: ImageIcon,
      permission: 'GET:/admin/media',
    },
  ]
  return items.filter((item) => authStore.hasPermission(item.permission))
})

const isItemActive = (item: NavItem) => {
  if (item.to === '/') {
    return route.path === '/'
  }
  if (item.matchPaths && item.matchPaths.length > 0) {
    return item.matchPaths.some((p) => {
      if (p === '/settings') {
        return route.path === '/settings'
      }
      return route.path === p || route.path.startsWith(`${p}/`)
    })
  }
  return route.path === item.to || route.path.startsWith(`${item.to}/`)
}

const isAnyLowFreqActive = computed(() => lowFreqItems.value.some((item) => isItemActive(item)))

watch(
  isAnyLowFreqActive,
  (active) => {
    if (active) {
      lowFreqExpanded.value = true
    }
  },
  { immediate: true },
)

const toggleLowFreq = () => {
  lowFreqExpanded.value = !lowFreqExpanded.value
  if (typeof window !== 'undefined') {
    localStorage.setItem(LOW_FREQ_EXPANDED_STORAGE_KEY, String(lowFreqExpanded.value))
  }
}

const currentPageTitle = computed(() => {
  for (const section of primarySections.value) {
    const matched = section.items.find((item) => isItemActive(item))
    if (matched) return matched.label
  }
  const matchedLow = lowFreqItems.value.find((item) => isItemActive(item))
  if (matchedLow) return matchedLow.label
  return 'Viva小铺 运营工作台'
})

const applyTheme = (theme: 'light' | 'dark') => {
  isDark.value = theme === 'dark'
  const root = document.documentElement
  if (theme === 'dark') {
    root.classList.add('dark')
  } else {
    root.classList.remove('dark')
  }
  localStorage.setItem('admin_theme', theme)
}

const toggleTheme = () => {
  applyTheme(isDark.value ? 'light' : 'dark')
}

const toggleSidebar = () => {
  sidebarCollapsed.value = !sidebarCollapsed.value
  sidebarUserToggled.value = true
  localStorage.setItem(SIDEBAR_COLLAPSED_STORAGE_KEY, String(sidebarCollapsed.value))
}

const handleResize = () => {
  if (sidebarUserToggled.value) return
  sidebarCollapsed.value = window.innerWidth < SIDEBAR_AUTO_COLLAPSE_WIDTH
}

const handleLogout = () => {
  authStore.logout()
  window.location.href = adminHref('/login')
}

onMounted(() => {
  locale.value = 'zh-CN'
  localStorage.setItem('admin_locale', 'zh-CN')

  const savedTheme = localStorage.getItem('admin_theme')
  if (savedTheme === 'light' || savedTheme === 'dark') {
    applyTheme(savedTheme)
  } else {
    const prefersDark = window.matchMedia?.('(prefers-color-scheme: dark)').matches
    applyTheme(prefersDark ? 'dark' : 'light')
  }

  const savedLowFreq = localStorage.getItem(LOW_FREQ_EXPANDED_STORAGE_KEY)
  if (savedLowFreq === 'true') {
    lowFreqExpanded.value = true
  }

  const savedCollapsed = localStorage.getItem(SIDEBAR_COLLAPSED_STORAGE_KEY)
  if (savedCollapsed !== null) {
    sidebarCollapsed.value = savedCollapsed === 'true'
    sidebarUserToggled.value = true
  } else {
    sidebarCollapsed.value = window.innerWidth < SIDEBAR_AUTO_COLLAPSE_WIDTH
  }
  window.addEventListener('resize', handleResize)

  adminAPI
    .getPublicConfig()
    .then((res) => {
      const payload = res.data?.data
      applySiteIcon(payload?.brand?.site_icon)
      if (typeof payload?.brand?.site_name === 'string' && payload.brand.site_name.trim()) {
        siteName.value = payload.brand.site_name.trim()
      }
      if (typeof payload?.brand?.site_url === 'string' && payload.brand.site_url.trim()) {
        siteUrl.value = payload.brand.site_url.trim()
      }
      const ver = payload?.app_version
      if (typeof ver === 'string') {
        appVersion.value = ver
      }
    })
    .catch(() => {})
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
})
</script>

<template>
  <div class="min-h-screen bg-background text-foreground">
    <div class="flex min-h-screen">
      <!-- Desktop Sidebar -->
      <aside
        class="hidden md:flex border-r border-border bg-card flex-col sticky top-0 h-screen overflow-y-auto transition-all duration-200"
        :class="sidebarCollapsed ? 'w-16' : 'w-60'"
      >
        <!-- Brand Header -->
        <div class="border-b border-border/60 py-4" :class="sidebarCollapsed ? 'px-2' : 'px-4'">
          <RouterLink v-if="!sidebarCollapsed" to="/" class="flex items-center gap-3 group">
            <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-emerald-500 via-teal-500 to-cyan-500 text-sm font-black text-white shadow-sm">
              V
            </div>
            <div class="min-w-0">
              <div class="truncate text-base font-bold tracking-tight text-foreground">
                {{ siteName }}
              </div>
              <div class="text-[11px] font-medium text-emerald-600 dark:text-emerald-400">
                极简运营工作台
              </div>
            </div>
          </RouterLink>
          <RouterLink
            v-else
            to="/"
            class="mx-auto flex h-9 w-9 items-center justify-center rounded-xl bg-gradient-to-br from-emerald-500 via-teal-500 to-cyan-500 text-sm font-black text-white shadow-sm"
            :title="siteName"
          >
            V
          </RouterLink>
        </div>

        <!-- Navigation -->
        <nav class="flex-1 overflow-y-auto py-3" :class="sidebarCollapsed ? 'px-2 space-y-2' : 'px-3 space-y-5'">
          <!-- Expanded Mode -->
          <template v-if="!sidebarCollapsed">
            <div v-for="section in primarySections" :key="section.id" class="space-y-1">
              <div class="px-2.5 pb-1 text-[11px] font-semibold uppercase tracking-wider text-muted-foreground/75">
                {{ section.label }}
              </div>
              <RouterLink
                v-for="item in section.items"
                :key="item.to"
                :to="item.to"
                class="flex items-center gap-2.5 rounded-lg px-2.5 py-2 text-sm font-medium transition-colors"
                :class="
                  isItemActive(item)
                    ? 'bg-emerald-500/12 text-emerald-700 dark:bg-emerald-500/15 dark:text-emerald-300 font-semibold'
                    : 'text-muted-foreground hover:bg-secondary/70 hover:text-foreground'
                "
              >
                <component
                  :is="item.icon"
                  class="h-4 w-4 shrink-0"
                  :class="isItemActive(item) ? 'text-emerald-600 dark:text-emerald-400' : ''"
                />
                <span class="truncate">{{ item.label }}</span>
              </RouterLink>
            </div>

            <!-- Collapsible Low-Frequency Toolbox -->
            <div v-if="lowFreqItems.length > 0" class="pt-1 border-t border-border/60">
              <button
                type="button"
                class="flex w-full items-center justify-between rounded-lg px-2.5 py-2 text-xs font-medium text-muted-foreground transition-colors hover:bg-secondary/60 hover:text-foreground"
                @click="toggleLowFreq"
              >
                <span class="flex items-center gap-2">
                  <Wrench class="h-3.5 w-3.5 shrink-0" />
                  <span>低频工具箱 ({{ lowFreqItems.length }})</span>
                </span>
                <component :is="lowFreqExpanded ? ChevronDown : ChevronRight" class="h-3.5 w-3.5 shrink-0" />
              </button>
              <div v-show="lowFreqExpanded" class="mt-1 space-y-0.5 pl-2">
                <RouterLink
                  v-for="item in lowFreqItems"
                  :key="item.to"
                  :to="item.to"
                  class="flex items-center gap-2 rounded-lg px-2.5 py-1.5 text-xs font-medium transition-colors"
                  :class="
                    isItemActive(item)
                      ? 'bg-secondary text-foreground font-semibold'
                      : 'text-muted-foreground hover:bg-secondary/60 hover:text-foreground'
                  "
                >
                  <component :is="item.icon" class="h-3.5 w-3.5 shrink-0" />
                  <span class="truncate">{{ item.label }}</span>
                </RouterLink>
              </div>
            </div>
          </template>

          <!-- Collapsed Mode (Icon Only) -->
          <template v-else>
            <template v-for="(section, sIdx) in primarySections" :key="`col-${section.id}`">
              <div v-if="sIdx > 0" class="my-1.5 border-t border-border/60" />
              <RouterLink
                v-for="item in section.items"
                :key="`col-${item.to}`"
                :to="item.to"
                class="flex items-center justify-center rounded-lg p-2.5 transition-colors"
                :class="
                  isItemActive(item)
                    ? 'bg-emerald-500/15 text-emerald-600 dark:text-emerald-400'
                    : 'text-muted-foreground hover:bg-secondary/70 hover:text-foreground'
                "
                :title="item.label"
              >
                <component :is="item.icon" class="h-4 w-4 shrink-0" />
              </RouterLink>
            </template>
          </template>
        </nav>

        <!-- Sidebar Footer -->
        <div class="border-t border-border/60">
          <div v-if="!sidebarCollapsed" class="px-4 py-2.5 text-[11px] text-muted-foreground flex items-center justify-between">
            <span>Viva小铺 定制版</span>
            <span v-if="appVersion" class="truncate max-w-[110px] font-mono text-[10px] opacity-70" :title="appVersion">
              {{ appVersion.slice(0, 12) }}
            </span>
          </div>
          <button
            type="button"
            class="flex w-full items-center justify-center py-2.5 text-muted-foreground hover:text-foreground hover:bg-secondary/70 transition-colors border-t border-border/40"
            :title="sidebarCollapsed ? '展开侧栏' : '收起侧栏'"
            @click="toggleSidebar"
          >
            <ChevronsLeft v-if="!sidebarCollapsed" class="h-4 w-4" />
            <ChevronsRight v-else class="h-4 w-4" />
          </button>
        </div>
      </aside>

      <!-- Mobile Sidebar (Sheet) -->
      <Sheet v-model:open="mobileNavOpen">
        <SheetContent side="left" class="w-68 p-0 flex flex-col">
          <SheetTitle class="sr-only">后台导航</SheetTitle>
          <div class="border-b border-border/60 px-4 py-4">
            <div class="flex items-center gap-3">
              <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-emerald-500 via-teal-500 to-cyan-500 text-sm font-black text-white">
                V
              </div>
              <div>
                <div class="text-base font-bold tracking-tight">{{ siteName }}</div>
                <div class="text-[11px] font-medium text-emerald-600 dark:text-emerald-400">极简运营工作台</div>
              </div>
            </div>
          </div>

          <nav class="flex-1 overflow-y-auto px-3 py-3 space-y-5">
            <div v-for="section in primarySections" :key="`m-${section.id}`" class="space-y-1">
              <div class="px-2.5 pb-1 text-[11px] font-semibold uppercase tracking-wider text-muted-foreground/75">
                {{ section.label }}
              </div>
              <RouterLink
                v-for="item in section.items"
                :key="`m-${item.to}`"
                :to="item.to"
                class="flex items-center gap-2.5 rounded-lg px-2.5 py-2 text-sm font-medium transition-colors"
                :class="
                  isItemActive(item)
                    ? 'bg-emerald-500/12 text-emerald-700 dark:bg-emerald-500/15 dark:text-emerald-300 font-semibold'
                    : 'text-muted-foreground hover:bg-secondary/70 hover:text-foreground'
                "
              >
                <component :is="item.icon" class="h-4 w-4 shrink-0" />
                <span class="truncate">{{ item.label }}</span>
              </RouterLink>
            </div>

            <div v-if="lowFreqItems.length > 0" class="pt-2 border-t border-border/60">
              <button
                type="button"
                class="flex w-full items-center justify-between rounded-lg px-2.5 py-2 text-xs font-medium text-muted-foreground hover:bg-secondary/60 hover:text-foreground"
                @click="toggleLowFreq"
              >
                <span class="flex items-center gap-2">
                  <Wrench class="h-3.5 w-3.5 shrink-0" />
                  <span>低频工具箱 ({{ lowFreqItems.length }})</span>
                </span>
                <component :is="lowFreqExpanded ? ChevronDown : ChevronRight" class="h-3.5 w-3.5 shrink-0" />
              </button>
              <div v-show="lowFreqExpanded" class="mt-1 space-y-0.5 pl-2">
                <RouterLink
                  v-for="item in lowFreqItems"
                  :key="`m-low-${item.to}`"
                  :to="item.to"
                  class="flex items-center gap-2 rounded-lg px-2.5 py-1.5 text-xs font-medium transition-colors"
                  :class="
                    isItemActive(item)
                      ? 'bg-secondary text-foreground font-semibold'
                      : 'text-muted-foreground hover:bg-secondary/60 hover:text-foreground'
                  "
                >
                  <component :is="item.icon" class="h-3.5 w-3.5 shrink-0" />
                  <span class="truncate">{{ item.label }}</span>
                </RouterLink>
              </div>
            </div>
          </nav>
        </SheetContent>
      </Sheet>

      <!-- Main Area -->
      <div class="flex-1 flex flex-col min-w-0">
        <header class="sticky top-0 z-20 flex items-center justify-between border-b border-border bg-background/95 backdrop-blur px-4 md:px-8 py-3 gap-2">
          <div class="flex items-center gap-2.5 min-w-0">
            <Button size="icon-sm" variant="ghost" class="md:hidden" @click="mobileNavOpen = true">
              <Menu class="h-5 w-5" />
            </Button>
            <Button
              size="icon-sm"
              variant="ghost"
              class="hidden md:inline-flex text-muted-foreground"
              :title="sidebarCollapsed ? '展开侧栏' : '收起侧栏'"
              @click="toggleSidebar"
            >
              <ChevronsRight v-if="sidebarCollapsed" class="h-4 w-4" />
              <ChevronsLeft v-else class="h-4 w-4" />
            </Button>
            <span class="truncate text-sm font-semibold text-foreground">
              {{ currentPageTitle }}
            </span>
          </div>

          <div class="flex items-center gap-2 shrink-0">
            <a
              :href="siteUrl || '/'"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex h-8 items-center gap-1.5 rounded-md border border-border bg-card px-2.5 text-xs font-medium text-muted-foreground transition-colors hover:bg-secondary hover:text-foreground"
            >
              <ExternalLink class="h-3.5 w-3.5 text-emerald-600 dark:text-emerald-400" />
              <span class="hidden sm:inline">访问前台小铺</span>
            </a>

            <Button size="icon-sm" variant="outline" :title="isDark ? '切换亮色' : '切换暗色'" @click="toggleTheme">
              <Sun v-if="isDark" class="h-4 w-4" />
              <Moon v-else class="h-4 w-4" />
            </Button>

            <Button variant="outline" size="sm" class="h-8 gap-1.5 text-xs" @click="handleLogout">
              <LogOut class="h-3.5 w-3.5" />
              <span class="hidden sm:inline">退出</span>
            </Button>
          </div>
        </header>

        <main class="min-w-0 flex-1 overflow-x-hidden px-4 py-5 md:px-8 md:py-6">
          <div class="min-w-0 max-w-7xl mx-auto">
            <RouterView />
          </div>
        </main>
      </div>
    </div>
  </div>
</template>
