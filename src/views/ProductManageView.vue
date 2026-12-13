<template>
  <el-card v-loading="loading">
    <div class="mb-5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <el-button :icon="ArrowLeft" @click="router.push({ name: 'product' })">
          返回标准产品
        </el-button>
        <h1 class="m-0 text-lg font-semibold">部件与工序管理</h1>
      </div>
      <el-button v-if="product" @click="editor = { kind: 'product', record: product }">
        编辑产品信息
      </el-button>
    </div>
    <el-alert v-if="failed" type="error" :closable="false" class="mb-4">
      <template #title>
        产品不存在或加载失败，请返回列表或重试。
        <el-button link type="primary" @click="load">重试</el-button>
      </template>
    </el-alert>
    <template v-if="product">
      <el-descriptions :column="1" border class="mb-6">
        <el-descriptions-item label="产品名称">{{ product.name }}</el-descriptions-item>
        <el-descriptions-item label="型号 / 规格">
          {{ product.model || '—' }} / {{ product.spec || '—' }}
        </el-descriptions-item>
        <el-descriptions-item label="状态">
          <el-tag :type="product.status === 1 ? 'success' : 'info'">
            {{ product.status === 1 ? '启用' : '停用' }}
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item v-if="product.remark" label="备注">
          {{ product.remark }}
        </el-descriptions-item>
      </el-descriptions>
      <ProductStructure
        :key="product.id"
        :product="product"
        :revision="revision"
        @edit="editor = $event" />
    </template>
  </el-card>
  <CatalogDialog v-if="editor" :editor="editor" @closed="editor = undefined" @saved="saved" />
</template>
<script setup lang="ts">
  import { ref, watch } from 'vue'
  import { useRoute, useRouter } from 'vue-router'
  import { ArrowLeft } from '@element-plus/icons-vue'
  import { productApi } from '@/api/product'
  import type { Product, CatalogEditor } from '@/types/productType'
  import ProductStructure from '@/components/product/ProductStructure.vue'
  import CatalogDialog from '@/components/product/CatalogDialog.vue'
  const route = useRoute()
  const router = useRouter()
  const product = ref<Product>()
  const editor = ref<CatalogEditor>()
  const revision = ref(0)
  const loading = ref(false)
  const failed = ref(false)
  let request = 0
  async function load() {
    const current = ++request
    const id = Number(route.params.id)
    failed.value = false
    if (!Number.isSafeInteger(id) || id <= 0) {
      product.value = undefined
      failed.value = true
      loading.value = false
      return
    }
    loading.value = true
    try {
      const res = await productApi.get(id)
      if (current === request) product.value = res.data
    } catch {
      if (current === request) {
        failed.value = true
        product.value = undefined
      }
    } finally {
      if (current === request) loading.value = false
    }
  }
  function saved() {
    const kind = editor.value?.kind
    editor.value = undefined
    if (kind === 'product') void load()
    else revision.value++
  }
  watch(
    () => route.params.id,
    () => {
      product.value = undefined
      editor.value = undefined
      void load()
    },
    { immediate: true }
  )
</script>
