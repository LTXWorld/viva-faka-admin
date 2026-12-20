<script setup lang="ts">
import { ref } from 'vue'
import { Megaphone, ExternalLink } from 'lucide-vue-next'
import { Button } from '@/components/ui/button'
import SettingsHomeAnnouncementTab from './components/SettingsHomeAnnouncementTab.vue'

const supportedLanguages = [
  { code: 'zh-CN' as const, name: '简体中文' },
  { code: 'zh-TW' as const, name: '繁體中文' },
  { code: 'en-US' as const, name: 'English' },
]
type SupportedLanguage = (typeof supportedLanguages)[number]['code']

const currentLang = ref<SupportedLanguage>('zh-CN')
const announcementTabRef = ref<InstanceType<typeof SettingsHomeAnnouncementTab> | null>(null)

const handleSave = async () => {
  await announcementTabRef.value?.save()
}
</script>

<template>
  <div class="space-y-6">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <div class="flex items-start gap-3">
        <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">
          <Megaphone class="h-5 w-5" />
        </div>
        <div>
          <h1 class="text-2xl font-semibold tracking-tight">首页弹窗公告</h1>
          <p class="mt-0.5 text-sm text-muted-foreground">
            开启后，访客进入 Viva小铺 首页时会自动弹出公告提醒（可用于维护通知、补货预告、优惠说明）。
          </p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2.5">
        <div class="flex rounded-lg border border-border bg-card p-1">
          <button
            v-for="lang in supportedLanguages"
            :key="lang.code"
            type="button"
            class="rounded-md px-2.5 py-1 text-xs font-medium transition-colors"
            :class="currentLang === lang.code ? 'bg-secondary text-foreground' : 'text-muted-foreground hover:text-foreground'"
            @click="currentLang = lang.code"
          >
            {{ lang.name }}
          </button>
        </div>

        <a
          href="/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex h-9 items-center gap-1.5 rounded-md border border-border bg-background px-3 text-xs font-medium text-muted-foreground transition-colors hover:bg-secondary hover:text-foreground"
        >
          <ExternalLink class="h-3.5 w-3.5" />
          预览前台
        </a>

        <Button
          size="sm"
          class="h-9 px-4"
          :disabled="announcementTabRef?.submitting"
          @click="handleSave"
        >
          {{ announcementTabRef?.submitting ? '保存中...' : '保存公告设置' }}
        </Button>
      </div>
    </div>

    <SettingsHomeAnnouncementTab
      ref="announcementTabRef"
      :current-lang="currentLang"
    />
  </div>
</template>
