<template>
  <el-dialog
    :model-value="true"
    title="手动添加上报记录"
    width="min(640px, 94vw)"
    :close-on-click-modal="false"
    :before-close="close">
    <el-alert title="管理员代报，提交后默认审核通过" type="info" :closable="false" class="mb-4" />
    <el-form label-position="top" :disabled="saving">
      <el-form-item label="上报人" required>
        <PlanResourceSelect
          :model-value="reporter?.id"
          :selected-label="reporter?.label"
          :fetch="fetchUsers"
          placeholder="搜索任意人员"
          @select="reporter = $event" />
      </el-form-item>
      <el-form-item label="生产计划" required>
        <PlanResourceSelect
          :model-value="selectedPlan?.id"
          :selected-label="selectedPlan?.label"
          :fetch="fetchPlans"
          placeholder="搜索生产中的计划"
          @select="selectPlan" />
      </el-form-item>
      <div v-loading="loading">
        <el-button v-if="failed" link type="primary" @click="selectPlan(selectedPlan!)">
          计划加载失败，重试
        </el-button>
        <el-form-item label="部件" required>
          <el-select
            v-model="partId"
            :disabled="loading || !plan"
            placeholder="请选择部件"
            @change="operationId = undefined">
            <el-option
              v-for="part in parts"
              :key="part.id"
              :value="part.id"
              :label="`${part.productName || ''} / ${part.partName}`" />
          </el-select>
        </el-form-item>
        <el-form-item label="工序" required>
          <el-select v-model="operationId" :disabled="!partId" placeholder="请选择工序">
            <el-option
              v-for="item in operations"
              :key="item.id"
              :value="item.id"
              :label="item.processName" />
          </el-select>
        </el-form-item>
      </div>
      <el-form-item label="上报日期" required>
        <el-date-picker
          v-model="reportDate"
          type="date"
          :disabled-date="(date: Date) => date.getTime() > Date.now()" />
      </el-form-item>
      <template v-if="operation?.standardFlag === 1">
        <el-form-item label="完成数量" required>
          <el-input-number v-model="quantity" :min="1" :max="2147483647" :precision="0" />
        </el-form-item>
        <el-form-item label="不良数量" required>
          <el-input-number v-model="defects" :min="0" :max="quantity || 0" :precision="0" />
        </el-form-item>
        <p>
          标准工时：{{ operation.stdTime ?? '未配置' }} 分钟/件；预计工时：{{ estimatedHours }} 小时
        </p>
      </template>
      <el-form-item v-else label="实际工时（小时）" required>
        <el-input-number v-model="hours" :min="0.01" :max="99999999.99" :precision="2" />
      </el-form-item>
      <el-form-item label="备注">
        <el-input v-model="remark" type="textarea" maxlength="255" show-word-limit />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button :disabled="saving" @click="close">取消</el-button>
      <el-button type="primary" :loading="saving" :disabled="loading || failed" @click="save">
        提交并通过
      </el-button>
    </template>
  </el-dialog>
</template>
<script setup lang="ts">
  import { computed, ref } from 'vue'
  import { ElMessage } from 'element-plus'
  import PlanResourceSelect, {
    type ResourceOption,
  } from '@/components/productionPlan/PlanResourceSelect.vue'
  import { userApi } from '@/api/user'
  import { productionPlanApi } from '@/api/productionPlan'
  import { planOperationReportApi } from '@/api/planOperationReport'
  import type { ProductionPlan } from '@/types/productionPlanType'
  const emit = defineEmits<{ closed: []; saved: [] }>()
  const reporter = ref<ResourceOption>()
  const selectedPlan = ref<ResourceOption>()
  const plan = ref<ProductionPlan>()
  const partId = ref<number>()
  const operationId = ref<number>()
  const reportDate = ref<Date>(new Date(new Date().setHours(0, 0, 0, 0)))
  const quantity = ref<number>(1)
  const defects = ref<number>(0)
  const hours = ref<number>(1)
  const remark = ref('')
  const loading = ref(false)
  const failed = ref(false)
  const saving = ref(false)
  let request = 0
  const parts = computed(() => plan.value?.parts?.filter((p) => p.enabled === 1) ?? [])
  const operations = computed(
    () =>
      parts.value.find((p) => p.id === partId.value)?.operations?.filter((o) => o.enabled === 1) ??
      []
  )
  const operation = computed(() => operations.value.find((o) => o.id === operationId.value))
  const estimatedHours = computed(() =>
    (((operation.value?.stdTime ?? 0) * (quantity.value || 0)) / 60).toFixed(2)
  )
  async function fetchUsers(query: string, page: number) {
    const res = await userApi.list({ keyword: query || undefined, pageNum: page, pageSize: 20 })
    return {
      total: res.data.total,
      list: res.data.list.map((user: { id: number; nickname: string }) => ({
        id: user.id,
        label: user.nickname,
      })),
    }
  }
  async function fetchPlans(query: string, page: number) {
    const res = await productionPlanApi.list({
      planNo: query || undefined,
      status: 2,
      pageNum: page,
      pageSize: 20,
    })
    return {
      total: res.data.total,
      list: res.data.list.map((p) => ({ id: p.id, label: p.planNo })),
    }
  }
  async function selectPlan(option: ResourceOption) {
    selectedPlan.value = option
    plan.value = undefined
    partId.value = undefined
    operationId.value = undefined
    const current = ++request
    loading.value = true
    failed.value = false
    try {
      const res = await productionPlanApi.get(option.id)
      if (current === request) plan.value = res.data
    } catch {
      if (current === request) failed.value = true
    } finally {
      if (current === request) loading.value = false
    }
  }
  async function save() {
    if (saving.value || loading.value) return
    if (!reporter.value || !plan.value || !partId.value || !operation.value || !reportDate.value) {
      ElMessage.warning('请选择上报人、计划、部件、工序和日期')
      return
    }
    const standard = operation.value.standardFlag === 1
    if (
      standard
        ? !quantity.value ||
          defects.value == null ||
          defects.value > quantity.value ||
          !(Number(operation.value.stdTime) > 0)
        : !(hours.value > 0)
    ) {
      ElMessage.warning('请检查数量、不良数量及工时，标准工序需配置有效标准工时')
      return
    }
    saving.value = true
    try {
      await planOperationReportApi.create({
        planId: plan.value.id,
        planPartId: partId.value,
        planProcessId: operation.value.id,
        reporterId: reporter.value.id,
        reportTime: reportDate.value.toISOString(),
        reportQty: standard ? quantity.value : undefined,
        defectQty: standard ? defects.value : undefined,
        workHours: standard ? undefined : hours.value,
        remark: remark.value.trim() || undefined,
      })
      ElMessage.success('上报记录已添加并审核通过')
      emit('saved')
    } catch {
      // 接口统一提示错误，保留表单便于修正后重试。
    } finally {
      saving.value = false
    }
  }
  function close() {
    if (!saving.value) emit('closed')
  }
</script>
