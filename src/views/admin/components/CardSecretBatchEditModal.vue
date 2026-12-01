<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import type { AdminCardSecretBatch } from '@/api/types'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Dialog, DialogContent, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { notifyError, notifySuccess } from '@/utils/notify'

const props = defineProps<{
  modelValue: boolean
  batch: AdminCardSecretBatch | null
}>()

const emit = defineEmits<{
  'update:modelValue': [value: boolean]
  saved: []
}>()

const { t } = useI18n()
const submitting = ref(false)
const form = reactive({
  unit_cost: '',
  note: '',
})

watch(
  () => [props.modelValue, props.batch] as const,
  ([open, batch]) => {
    if (!open || !batch) return
    form.unit_cost = String(batch.unit_cost ?? '0.00')
    form.note = String(batch.note ?? '')
  },
  { immediate: true }
)

const totalCount = computed(() => {
  const b = props.batch
  if (!b) return 0
  return Number(b.batch_total_count || b.total_count || 0)
})

const estimatedTotalCost = computed(() => {
  const unit = Number(form.unit_cost)
  if (!Number.isFinite(unit) || unit < 0 || totalCount.value <= 0) return '0.00'
  return (unit * totalCount.value).toFixed(2)
})

const close = () => emit('update:modelValue', false)

const handleSave = async () => {
  if (!props.batch) return
  const unit = Number(form.unit_cost)
  if (!Number.isFinite(unit) || unit < 0) {
    notifyError(t('admin.cardSecretProfits.errors.invalidUnitCost'))
    return
  }
  submitting.value = true
  try {
    await adminAPI.updateCardSecretBatch(props.batch.id, {
      unit_cost: unit.toFixed(2),
      note: form.note.trim(),
    })
    notifySuccess(t('admin.cardSecretProfits.alerts.batchUpdated'))
    emit('saved')
    close()
  } catch (err: any) {
    notifyError(err?.response?.data?.message || err?.message || t('admin.cardSecretProfits.errors.updateFailed'))
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <Dialog :open="modelValue" @update:open="(val) => emit('update:modelValue', val)">
    <DialogContent class="sm:max-w-md">
      <DialogHeader>
        <DialogTitle>{{ t('admin.cardSecretProfits.editModal.title') }}</DialogTitle>
      </DialogHeader>
      <div v-if="batch" class="space-y-4 py-2">
        <div class="rounded-lg border border-border bg-muted/30 px-3 py-2 text-xs text-muted-foreground">
          <div>{{ t('admin.cardSecrets.batchNoLabel') }}：<span class="font-mono text-foreground">{{ batch.batch_no || `#${batch.id}` }}</span></div>
          <div class="mt-1">{{ t('admin.cardSecretProfits.editModal.batchCount', { count: totalCount }) }}</div>
        </div>
        <div>
          <label class="mb-1.5 block text-xs font-medium text-muted-foreground">
            {{ t('admin.cardSecrets.unitCostLabel') }}
          </label>
          <Input v-model="form.unit_cost" type="number" min="0" step="0.01" placeholder="0.00" />
          <p class="mt-1 text-xs text-muted-foreground">
            {{ t('admin.cardSecrets.estimatedTotalCost', { count: totalCount, total: estimatedTotalCost }) }}
          </p>
        </div>
        <div>
          <label class="mb-1.5 block text-xs font-medium text-muted-foreground">
            {{ t('admin.cardSecrets.noteLabel') }}
          </label>
          <Input v-model="form.note" :placeholder="t('admin.cardSecrets.notePlaceholder')" />
        </div>
      </div>
      <DialogFooter>
        <Button type="button" variant="outline" @click="close">{{ t('admin.common.cancel') }}</Button>
        <Button type="button" :disabled="submitting" @click="handleSave">
          {{ submitting ? t('admin.common.saving') : t('admin.common.save') }}
        </Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
</template>
