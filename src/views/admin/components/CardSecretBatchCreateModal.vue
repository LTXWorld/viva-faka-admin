<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import { Button } from '@/components/ui/button'
import { Dialog, DialogContent, DialogDescription, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Input } from '@/components/ui/input'
import { Switch } from '@/components/ui/switch'
import { Textarea } from '@/components/ui/textarea'
import FileInput from '@/components/FileInput.vue'

const props = defineProps<{
  modelValue: boolean
  productId: number
  skuId: number
  requireSkuSelection?: boolean
  inline?: boolean
  productName?: string
  skuLabel?: string
}>()

const emit = defineEmits<{
  'update:modelValue': [value: boolean]
  success: []
}>()

const { t } = useI18n()

// --- Manual batch create ---
const batchForm = ref({
  secrets: '',
  batch_no: '',
  note: '',
  unit_cost: '',
  deduplicate: true,
})
const batchSubmitting = ref(false)
const batchError = ref('')
const batchSuccess = ref('')

const parsedBatchSecretsCount = computed(() => {
  const lines = batchForm.value.secrets
    .split(/\r?\n/)
    .map((item) => item.trim())
    .filter((item) => item)
  if (!batchForm.value.deduplicate) return lines.length
  return new Set(lines).size
})

const estimatedBatchTotalCost = computed(() => {
  const unit = Number(batchForm.value.unit_cost)
  if (!Number.isFinite(unit) || unit <= 0 || parsedBatchSecretsCount.value <= 0) return ''
  return (unit * parsedBatchSecretsCount.value).toFixed(2)
})

// --- CSV import ---
const importForm = ref({
  file: null as File | null,
  batch_no: '',
  note: '',
  unit_cost: '',
  deduplicate: true,
})
const importSubmitting = ref(false)
const importError = ref('')
const importSuccess = ref('')

watch(
  () => [props.modelValue, props.productId, props.skuId] as const,
  ([open]) => {
    if (!open) return
    batchError.value = ''
    batchSuccess.value = ''
    importError.value = ''
    importSuccess.value = ''
  }
)

const resetBatchForm = () => {
  batchForm.value.secrets = ''
  batchForm.value.batch_no = ''
  batchForm.value.note = ''
  batchForm.value.unit_cost = ''
  batchForm.value.deduplicate = true
  batchError.value = ''
  batchSuccess.value = ''
}

const handleBatchCreate = async () => {
  batchError.value = ''
  batchSuccess.value = ''
  if (!props.productId) {
    batchError.value = t('admin.cardSecrets.errors.productRequired')
    return
  }
  if (props.requireSkuSelection && !props.skuId) {
    batchError.value = t('admin.cardSecrets.errors.skuRequired')
    return
  }
  const secrets = batchForm.value.secrets
    .split(/\r?\n/)
    .map((item) => item.trim())
    .filter((item) => item)
  if (!secrets.length) {
    batchError.value = t('admin.cardSecrets.errors.secretsRequired')
    return
  }

  batchSubmitting.value = true
  try {
    const unitCostRaw = String(batchForm.value.unit_cost ?? '').trim()
    await adminAPI.createCardSecretBatch({
      product_id: props.productId,
      sku_id: props.skuId || undefined,
      secrets,
      batch_no: batchForm.value.batch_no.trim(),
      note: batchForm.value.note.trim(),
      unit_cost: unitCostRaw !== '' ? unitCostRaw : undefined,
      deduplicate: batchForm.value.deduplicate,
    })
    batchSuccess.value = t('admin.cardSecrets.success.batchCreated')
    batchForm.value.secrets = ''
    emit('success')
  } catch (err: any) {
    batchError.value = err.message || t('admin.cardSecrets.errors.batchFailed')
  } finally {
    batchSubmitting.value = false
  }
}

const handleFileChange = (files: FileList | null) => {
  importForm.value.file = (files && files[0]) || null
}

const clearImportFile = () => {
  importForm.value.file = null
}

const resetImportForm = () => {
  clearImportFile()
  importForm.value.batch_no = ''
  importForm.value.note = ''
  importForm.value.unit_cost = ''
  importForm.value.deduplicate = true
  importError.value = ''
  importSuccess.value = ''
}

const handleImport = async () => {
  importError.value = ''
  importSuccess.value = ''
  if (!props.productId) {
    importError.value = t('admin.cardSecrets.errors.productRequired')
    return
  }
  if (props.requireSkuSelection && !props.skuId) {
    importError.value = t('admin.cardSecrets.errors.skuRequired')
    return
  }
  if (!importForm.value.file) {
    importError.value = t('admin.cardSecrets.errors.fileRequired')
    return
  }

  importSubmitting.value = true
  try {
    const formData = new FormData()
    formData.append('product_id', String(props.productId))
    if (props.skuId > 0) {
      formData.append('sku_id', String(props.skuId))
    }
    formData.append('batch_no', importForm.value.batch_no.trim())
    formData.append('note', importForm.value.note.trim())
    const importUnitCost = String(importForm.value.unit_cost ?? '').trim()
    if (importUnitCost !== '') {
      formData.append('unit_cost', importUnitCost)
    }
    formData.append('deduplicate', String(importForm.value.deduplicate))
    formData.append('file', importForm.value.file)
    await adminAPI.importCardSecretCSV(formData)
    importSuccess.value = t('admin.cardSecrets.success.imported')
    resetImportForm()
    emit('success')
  } catch (err: any) {
    importError.value = err.message || t('admin.cardSecrets.errors.importFailed')
  } finally {
    importSubmitting.value = false
  }
}
</script>

<template>
  <template v-if="inline">
    <div v-if="modelValue" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- Manual batch create -->
      <div class="rounded-xl border border-border bg-card p-6">
        <h2 class="text-lg font-semibold text-foreground mb-4">{{ t('admin.cardSecrets.batchTitle') }}</h2>
        <form class="space-y-4" @submit.prevent="handleBatchCreate">
          <div>
            <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.secretsLabel') }} *</label>
            <Textarea v-model="batchForm.secrets" rows="6" :placeholder="t('admin.cardSecrets.secretsPlaceholder')" />
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.batchNoLabel') }}</label>
              <Input v-model="batchForm.batch_no" placeholder="BATCH-20260203-001" />
            </div>
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.unitCostLabel') }}</label>
              <Input v-model="batchForm.unit_cost" type="number" min="0" step="0.01" placeholder="0.00" />
              <p v-if="estimatedBatchTotalCost" class="mt-1 text-[11px] text-muted-foreground">
                {{ t('admin.cardSecrets.estimatedTotalCost', { count: parsedBatchSecretsCount, total: estimatedBatchTotalCost }) }}
              </p>
            </div>
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.noteLabel') }}</label>
              <Input v-model="batchForm.note" :placeholder="t('admin.cardSecrets.notePlaceholder')" />
            </div>
          </div>
          <div class="flex items-start justify-between gap-4 border-y border-border py-3">
            <div>
              <label for="card-secret-batch-deduplicate" class="text-sm font-medium text-foreground">
                {{ t('admin.cardSecrets.deduplicateLabel') }}
              </label>
              <p class="mt-1 text-xs text-muted-foreground">{{ t('admin.cardSecrets.deduplicateHint') }}</p>
            </div>
            <Switch id="card-secret-batch-deduplicate" v-model="batchForm.deduplicate" class="mt-0.5" />
          </div>
          <div v-if="batchError" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
            {{ batchError }}
          </div>
          <div v-if="batchSuccess" class="rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-sm text-emerald-700">
            {{ batchSuccess }}
          </div>
          <div class="flex flex-col-reverse gap-3 sm:flex-row sm:justify-end">
            <Button class="w-full sm:w-auto" type="button" variant="outline" @click="resetBatchForm">{{ t('admin.common.reset') }}</Button>
            <Button class="w-full sm:w-auto" type="submit" :disabled="batchSubmitting || !!(props.requireSkuSelection && !props.skuId)">
              {{ batchSubmitting ? t('admin.cardSecrets.submitting') : t('admin.cardSecrets.submitBatch') }}
            </Button>
          </div>
        </form>
      </div>

      <!-- CSV import -->
      <div class="rounded-xl border border-border bg-card p-6">
        <h2 class="text-lg font-semibold text-foreground mb-4">{{ t('admin.cardSecrets.importTitle') }}</h2>
        <form class="space-y-4" @submit.prevent="handleImport">
          <div>
            <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.csvLabel') }} *</label>
            <div class="flex flex-wrap items-center gap-2">
              <FileInput
                accept=".csv"
                :button-text="t('admin.cardSecrets.csvChoose')"
                @change="handleFileChange"
              />
              <Button v-if="importForm.file" type="button" size="sm" variant="ghost" @click="clearImportFile">{{ t('admin.cardSecrets.csvClear') }}</Button>
            </div>
            <p class="mt-2 text-xs text-muted-foreground">{{ t('admin.cardSecrets.csvHint') }}</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.batchNoLabel') }}</label>
              <Input v-model="importForm.batch_no" placeholder="BATCH-20260203-002" />
            </div>
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.unitCostLabel') }}</label>
              <Input v-model="importForm.unit_cost" type="number" min="0" step="0.01" placeholder="0.00" />
            </div>
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.noteLabel') }}</label>
              <Input v-model="importForm.note" :placeholder="t('admin.cardSecrets.importNotePlaceholder')" />
            </div>
          </div>
          <div class="flex items-start justify-between gap-4 border-y border-border py-3">
            <div>
              <label for="card-secret-csv-deduplicate" class="text-sm font-medium text-foreground">
                {{ t('admin.cardSecrets.deduplicateLabel') }}
              </label>
              <p class="mt-1 text-xs text-muted-foreground">{{ t('admin.cardSecrets.deduplicateHint') }}</p>
            </div>
            <Switch id="card-secret-csv-deduplicate" v-model="importForm.deduplicate" class="mt-0.5" />
          </div>
          <div v-if="importError" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
            {{ importError }}
          </div>
          <div v-if="importSuccess" class="rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-sm text-emerald-700">
            {{ importSuccess }}
          </div>
          <div class="flex flex-col-reverse gap-3 sm:flex-row sm:justify-end">
            <Button class="w-full sm:w-auto" type="button" variant="outline" @click="resetImportForm">{{ t('admin.common.reset') }}</Button>
            <Button class="w-full sm:w-auto" type="submit" :disabled="importSubmitting || !!(props.requireSkuSelection && !props.skuId)">
              {{ importSubmitting ? t('admin.cardSecrets.importing') : t('admin.cardSecrets.startImport') }}
            </Button>
          </div>
        </form>
      </div>
    </div>
  </template>

  <Dialog v-else :open="modelValue" @update:open="(val) => emit('update:modelValue', val)">
    <DialogContent class="w-[95vw] max-w-5xl max-h-[90vh] overflow-y-auto">
      <DialogHeader>
        <DialogTitle>
          {{ productName ? `导入卡密 · ${productName}` : t('admin.cardSecrets.batchTitle') }}
        </DialogTitle>
        <DialogDescription v-if="skuLabel || (requireSkuSelection && !skuId)">
          <span v-if="requireSkuSelection && !skuId" class="text-destructive">
            {{ t('admin.cardSecrets.errors.skuRequired') }}
          </span>
          <span v-else-if="skuLabel">
            {{ t('admin.cardSecrets.skuLabel') }}：{{ skuLabel }}
          </span>
        </DialogDescription>
      </DialogHeader>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 pt-1">
        <!-- Manual batch create -->
        <div class="rounded-xl border border-border bg-card p-5">
          <h3 class="text-base font-semibold text-foreground mb-4">{{ t('admin.cardSecrets.batchTitle') }}</h3>
          <form class="space-y-4" @submit.prevent="handleBatchCreate">
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.secretsLabel') }} *</label>
              <Textarea v-model="batchForm.secrets" rows="6" :placeholder="t('admin.cardSecrets.secretsPlaceholder')" />
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.batchNoLabel') }}</label>
                <Input v-model="batchForm.batch_no" placeholder="BATCH-20260203-001" />
              </div>
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.unitCostLabel') }}</label>
                <Input v-model="batchForm.unit_cost" type="number" min="0" step="0.01" placeholder="0.00" />
                <p v-if="estimatedBatchTotalCost" class="mt-1 text-[11px] text-muted-foreground">
                  {{ t('admin.cardSecrets.estimatedTotalCost', { count: parsedBatchSecretsCount, total: estimatedBatchTotalCost }) }}
                </p>
              </div>
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.noteLabel') }}</label>
                <Input v-model="batchForm.note" :placeholder="t('admin.cardSecrets.notePlaceholder')" />
              </div>
            </div>
            <div class="flex items-start justify-between gap-4 border-y border-border py-3">
              <div>
                <label for="card-secret-modal-batch-deduplicate" class="text-sm font-medium text-foreground">
                  {{ t('admin.cardSecrets.deduplicateLabel') }}
                </label>
                <p class="mt-1 text-xs text-muted-foreground">{{ t('admin.cardSecrets.deduplicateHint') }}</p>
              </div>
              <Switch id="card-secret-modal-batch-deduplicate" v-model="batchForm.deduplicate" class="mt-0.5" />
            </div>
            <div v-if="batchError" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
              {{ batchError }}
            </div>
            <div v-if="batchSuccess" class="rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-sm text-emerald-700">
              {{ batchSuccess }}
            </div>
            <div class="flex flex-col-reverse gap-3 sm:flex-row sm:justify-end">
              <Button class="w-full sm:w-auto" type="button" variant="outline" @click="resetBatchForm">{{ t('admin.common.reset') }}</Button>
              <Button class="w-full sm:w-auto" type="submit" :disabled="batchSubmitting || !!(props.requireSkuSelection && !props.skuId)">
                {{ batchSubmitting ? t('admin.cardSecrets.submitting') : t('admin.cardSecrets.submitBatch') }}
              </Button>
            </div>
          </form>
        </div>

        <!-- CSV import -->
        <div class="rounded-xl border border-border bg-card p-5">
          <h3 class="text-base font-semibold text-foreground mb-4">{{ t('admin.cardSecrets.importTitle') }}</h3>
          <form class="space-y-4" @submit.prevent="handleImport">
            <div>
              <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.csvLabel') }} *</label>
              <div class="flex flex-wrap items-center gap-2">
                <FileInput
                  accept=".csv"
                  :button-text="t('admin.cardSecrets.csvChoose')"
                  @change="handleFileChange"
                />
                <Button v-if="importForm.file" type="button" size="sm" variant="ghost" @click="clearImportFile">{{ t('admin.cardSecrets.csvClear') }}</Button>
              </div>
              <p class="mt-2 text-xs text-muted-foreground">{{ t('admin.cardSecrets.csvHint') }}</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.batchNoLabel') }}</label>
                <Input v-model="importForm.batch_no" placeholder="BATCH-20260203-002" />
              </div>
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.unitCostLabel') }}</label>
                <Input v-model="importForm.unit_cost" type="number" min="0" step="0.01" placeholder="0.00" />
              </div>
              <div>
                <label class="block text-xs font-medium text-muted-foreground mb-1.5">{{ t('admin.cardSecrets.noteLabel') }}</label>
                <Input v-model="importForm.note" :placeholder="t('admin.cardSecrets.importNotePlaceholder')" />
              </div>
            </div>
            <div class="flex items-start justify-between gap-4 border-y border-border py-3">
              <div>
                <label for="card-secret-modal-csv-deduplicate" class="text-sm font-medium text-foreground">
                  {{ t('admin.cardSecrets.deduplicateLabel') }}
                </label>
                <p class="mt-1 text-xs text-muted-foreground">{{ t('admin.cardSecrets.deduplicateHint') }}</p>
              </div>
              <Switch id="card-secret-modal-csv-deduplicate" v-model="importForm.deduplicate" class="mt-0.5" />
            </div>
            <div v-if="importError" class="rounded-lg border border-destructive/30 bg-destructive/10 p-3 text-sm text-destructive">
              {{ importError }}
            </div>
            <div v-if="importSuccess" class="rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-sm text-emerald-700">
              {{ importSuccess }}
            </div>
            <div class="flex flex-col-reverse gap-3 sm:flex-row sm:justify-end">
              <Button class="w-full sm:w-auto" type="button" variant="outline" @click="resetImportForm">{{ t('admin.common.reset') }}</Button>
              <Button class="w-full sm:w-auto" type="submit" :disabled="importSubmitting || !!(props.requireSkuSelection && !props.skuId)">
                {{ importSubmitting ? t('admin.cardSecrets.importing') : t('admin.cardSecrets.startImport') }}
              </Button>
            </div>
          </form>
        </div>
      </div>
    </DialogContent>
  </Dialog>
</template>
