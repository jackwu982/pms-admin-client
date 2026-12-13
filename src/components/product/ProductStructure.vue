<template>
  <div v-loading="loading" class="px-6 py-3">
    <div v-if="failed" class="flex items-center gap-3">
      <span>产品结构加载失败</span>
      <el-button link type="primary" @click="load">重新加载</el-button>
    </div>
    <el-table
      v-else
      :data="parts"
      row-key="id"
      size="small"
      empty-text="暂无部件，请点击产品右侧的新增部件">
      <el-table-column type="expand">
        <template #default="{ row: part }">
          <el-table
            :data="part.operations ?? []"
            row-key="id"
            class="my-3"
            empty-text="暂无工序，请点击部件右侧的新增工序">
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
                        part: part as Part,
                        record: row as Operation,
                      })
                    ">
                    编辑
                  </el-button>
                  <el-dropdown :disabled="busy.has(row.id)" trigger="click">
                    <el-button link type="primary">
                      更多
                      <el-icon class="el-icon--right"><ArrowDown /></el-icon>
                    </el-button>
                    <template #dropdown>
                      <el-dropdown-menu>
                        <el-dropdown-item @click="removeItem('operation', row as Operation)">
                          删除
                        </el-dropdown-item>
                      </el-dropdown-menu>
                    </template>
                  </el-dropdown>
                </div>
              </template>
            </el-table-column>
          </el-table>
        </template>
      </el-table-column>
      <el-table-column prop="name" label="部件名称" min-width="160" show-overflow-tooltip />
      <el-table-column label="工序数" width="90">
        <template #default="{ row }">{{ row.operations?.length ?? 0 }}</template>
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
              @click="emit('edit', { kind: 'part', product, record: row as Part })">
              编辑
            </el-button>

            <el-dropdown :disabled="busy.has(row.id)" trigger="click">
              <el-button link type="primary">
                更多
                <el-icon class="el-icon--right"><ArrowDown /></el-icon>
              </el-button>
              <template #dropdown>
                <el-dropdown-menu>
                  <el-dropdown-item
                    @click="emit('edit', { kind: 'operation', product, part: row as Part })">
                    新增工序
                  </el-dropdown-item>
                  <el-dropdown-item divided @click="removeItem('part', row as Part)">
                    删除
                  </el-dropdown-item>
                </el-dropdown-menu>
              </template>
            </el-dropdown>
          </div>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>

<script setup lang="ts">
  import { ArrowDown } from '@element-plus/icons-vue'
  import { reactive, ref, watch } from 'vue'
  import { ElMessage, ElMessageBox } from 'element-plus'
  import { productApi, partApi, operationApi } from '@/api/product'
  import type { CatalogEditor, Operation, Part, Product } from '@/types/productType'

  const props = defineProps<{ product: Product; revision: number }>()
  const emit = defineEmits<{ edit: [editor: CatalogEditor] }>()
  const parts = ref<Part[]>([])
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
      if (current === requestId) parts.value = res.data.parts ?? []
    } catch {
      if (current === requestId) failed.value = true
    } finally {
      if (current === requestId) loading.value = false
    }
  }
  watch(() => [props.product.id, props.revision], load, { immediate: true })
</script>
