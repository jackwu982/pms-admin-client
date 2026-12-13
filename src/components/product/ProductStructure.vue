<template>
  <div v-loading="loading">
    <div v-if="failed" class="flex flex-wrap items-center gap-3">
      <span>产品结构加载失败</span>
      <el-button link type="primary" @click="load">重新加载</el-button>
    </div>
    <div v-else class="grid gap-5 lg:grid-cols-[260px_minmax(0,1fr)]">
      <section class="rounded-lg border border-gray-200 p-4">
        <div class="mb-4 flex items-center justify-between">
          <h2 class="m-0 text-base font-semibold">
            部件
            <span class="text-gray-400">{{ parts.length }}</span>
          </h2>
          <el-button link type="primary" @click="emit('edit', { kind: 'part', product })">
            新增部件
          </el-button>
        </div>
        <el-empty v-if="!parts.length" description="暂无部件" :image-size="60" />
        <div class="flex flex-col gap-2">
          <button
            v-for="part in parts"
            :key="part.id"
            type="button"
            class="w-full cursor-pointer rounded-lg border p-3 text-left transition-colors"
            :class="
              selectedPartId === part.id
                ? 'border-blue-300 bg-blue-50'
                : 'border-gray-200 bg-white hover:bg-gray-50'
            "
            :aria-pressed="selectedPartId === part.id"
            @click="selectedPartId = part.id">
            <div class="flex items-center justify-between gap-2">
              <span class="min-w-0 font-medium break-words">{{ part.name }}</span>
              <el-tag size="small" :type="part.status === 1 ? 'success' : 'info'">
                {{ part.status === 1 ? '启用' : '停用' }}
              </el-tag>
            </div>
            <div class="mt-2 text-xs text-gray-500">{{ part.operations?.length ?? 0 }} 道工序</div>
          </button>
        </div>
      </section>
      <section v-if="selectedPart" class="min-w-0 rounded-lg border border-gray-200 p-4">
        <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="m-0 text-base font-semibold">{{ selectedPart.name }}</h2>
            <p class="mt-1 mb-0 text-sm text-gray-500">
              {{ selectedPart.remark || '管理此部件的标准工序与工时' }}
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <el-button @click="emit('edit', { kind: 'part', product, record: selectedPart })">
              编辑部件
            </el-button>
            <el-button
              type="danger"
              plain
              :disabled="busy.has(selectedPart.id)"
              @click="removeItem('part', selectedPart)">
              删除部件
            </el-button>
            <el-button
              type="primary"
              @click="emit('edit', { kind: 'operation', product, part: selectedPart })">
              新增工序
            </el-button>
          </div>
        </div>
        <el-table
          :data="selectedPart.operations ?? []"
          row-key="id"
          class="my-3"
          empty-text="暂无工序，点击右上方新增工序">
          <el-table-column prop="name" label="工序名称" min-width="160" show-overflow-tooltip />
          <el-table-column label="标准工序" width="100">
            <template #default="{ row }">{{ row.standardFlag === 1 ? '是' : '否' }}</template>
          </el-table-column>
          <el-table-column label="标准工时（分钟）" min-width="150">
            <template #default="{ row }">{{ row.stdTime ?? '-' }}</template>
          </el-table-column>
          <el-table-column label="状态" width="90">
            <template #default="{ row }">{{ row.status === 1 ? '启用' : '停用' }}</template>
          </el-table-column>
          <el-table-column prop="remark" label="备注" min-width="140" show-overflow-tooltip />
          <el-table-column label="操作" width="150" fixed="right">
            <template #default="{ row }">
              <div class="table-row-actions">
                <el-button
                  link
                  type="primary"
                  @click="
                    emit('edit', {
                      kind: 'operation',
                      product,
                      part: selectedPart,
                      record: row as Operation,
                    })
                  ">
                  编辑
                </el-button>
                <el-button
                  link
                  type="danger"
                  :disabled="busy.has(row.id)"
                  @click="removeItem('operation', row as Operation)">
                  删除
                </el-button>
              </div>
            </template>
          </el-table-column>
        </el-table>
      </section>
      <el-empty v-else description="先新增一个部件，再配置工序" />
    </div>
  </div>
</template>

<script setup lang="ts">
  import { computed, reactive, ref, watch } from 'vue'
  import { ElMessage, ElMessageBox } from 'element-plus'
  import { productApi, partApi, operationApi } from '@/api/product'
  import type { CatalogEditor, Operation, Part, Product } from '@/types/productType'

  const props = defineProps<{ product: Product; revision: number }>()
  const emit = defineEmits<{ edit: [editor: CatalogEditor] }>()
  const parts = ref<Part[]>([])
  const selectedPartId = ref<number>()
  const selectedPart = computed(() => parts.value.find((part) => part.id === selectedPartId.value))
  const loading = ref(false)
  const failed = ref(false)
  const busy = reactive(new Set<number>())
  async function removeItem(kind: 'part' | 'operation', item: Part | Operation) {
    if (busy.has(item.id)) return
    busy.add(item.id)
    const label = kind === 'part' ? '部件' : '工序'
    try {
      await ElMessageBox.confirm(
        `确定删除${label}“${item.name}”吗？${kind === 'part' ? '删除后所属工序也将不再显示。' : ''}已有生产计划快照不受影响。`,
        `删除${label}`,
        { type: 'warning', confirmButtonText: '删除', cancelButtonText: '取消' }
      )
      await (kind === 'part' ? partApi : operationApi).remove(item.id)
      ElMessage.success(`${label}已删除`)
      await load()
    } catch {
      // 取消时保留数据；请求失败由统一接口处理提示。
    } finally {
      busy.delete(item.id)
    }
  }
  let requestId = 0
  async function load() {
    const current = ++requestId
    loading.value = true
    failed.value = false
    try {
      const res = await productApi.get(props.product.id)
      if (current === requestId) {
        parts.value = res.data.parts ?? []
        if (!parts.value.some((part) => part.id === selectedPartId.value)) {
          selectedPartId.value = parts.value[0]?.id
        }
      }
    } catch {
      if (current === requestId) failed.value = true
    } finally {
      if (current === requestId) loading.value = false
    }
  }
  watch(() => [props.product.id, props.revision], load, { immediate: true })
</script>
