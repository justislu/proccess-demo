<template>
  <n-space vertical class="dashboard">
    <!-- Header -->
    <div class="header">
      <n-input
        v-model:value="searchQuery"
        placeholder="Search for projects and workflows"
        style="width: 300px;color: white;"
        @keyup.enter="applySearch"
      />
      <n-select v-model:value="sortOption" :options="sortOptions" style="width: 160px" @update:value="applySort" />
      <n-button type="primary" @click="showCreateModal = true">Create</n-button>
    </div>

    <!-- Workflows -->
    <n-grid :cols="3" :x-gap="20" :y-gap="20" responsive="screen">
      <n-gi v-for="workflow in displayedWorkflows" :key="workflow.id">
        <workflow-card
          :workflow="workflow"
          @delete="handleDeleteWorkflow"
        />
      </n-gi>
    </n-grid>

    <!-- Create Modal -->
    <n-modal v-model:show="showCreateModal" preset="dialog" title="确定新增项目？" :on-close="resetForm">
      <n-form ref="formRef" :model="createForm" :rules="rules" label-width="80">
        <n-form-item path="name" label="名称">
          <n-input v-model:value="createForm.name" placeholder="请输入名称" />
        </n-form-item>
        <n-form-item path="description" label="描述">
          <n-input
            v-model:value="createForm.description"
            type="textarea"
            :autosize="{ minRows: 3 }"
            placeholder="请输入描述"
          />
        </n-form-item>
      </n-form>
      <template #action>
        <div style="padding: 10px; display: flex; justify-content: flex-end">
          <n-button @click="showCreateModal = false" style="margin-right: 10px">取消</n-button>
          <n-button type="primary" @click="submitCreate">确定</n-button>
        </div>
      </template>
    </n-modal>
  </n-space>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import WorkflowCard from './workCard.vue'
import {
  NInput,
  NSelect,
  NButton,
  NSpace,
  NGrid,
  NGi,
  NModal,
  NForm,
  NFormItem
} from 'naive-ui'

// LocalStorage key
const STORAGE_KEY = 'workflow_list'

// 初始化数据：从 localStorage 读取或使用默认值
const defaultWorkflows = [
  {
    id: 1,
    title: 'testzxf',
    description: 'Add a description to help your team understand this workflow',
    author: 'Soybean',
    created: '2025-6-18 12:26:36',
    modified: '1 day ago',
    totalRuns: 0,
    image: 'https://img1.baidu.com/it/u=2808445797,599584361&fm=253&fmt=auto&app=120&f=JPEG?w=1422&h=800',
    defaultData: {
      nodes: [
        { id: 'node1', type: 'input', label: '数据源01', x: 100, y: 100 },
        { id: 'node2', type: 'process', label: '清洗数据', x: 300, y: 150 },
        { id: 'node3', type: 'output', label: '结果输出', x: 500, y: 100 },
        { id: 'node4', type: 'script', label: '脚本执行', x: 300, y: 300 }
      ],
      edges: [
        { source: 'node1', target: 'node2', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node3', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node4', sourcePort: 'bottom', targetPort: 'top' }
      ]
    }
  },
  {
    id: 2,
    title: 'test',
    description: 'Add a description to help your team understand this workflow',
    author: 'Soybean',
    created: '2025-6-18 14:26:36',
    modified: 'almost 2 years ago',
    totalRuns: 0,
    image: 'https://img1.baidu.com/it/u=2808445797,599584361&fm=253&fmt=auto&app=120&f=JPEG?w=1422&h=800',
    defaultData: {
      nodes: [
        { id: 'node1', type: 'input', label: '上传文件', x: 100, y: 100 },
        { id: 'node2', type: 'converter', label: '转换格式', x: 300, y: 150 },
        { id: 'node3', type: 'output', label: '下载文件', x: 500, y: 100 },
        { id: 'node4', type: 'script', label: '后处理脚本', x: 300, y: 300 }
      ],
      edges: [
        { source: 'node1', target: 'node2', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node3', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node4', sourcePort: 'bottom', targetPort: 'top' }
      ]
    }
  },
  {
    id: 3,
    title: 'Simple Content Discovery',
    description: 'Enumerate subdomains and discover URLs through multiple ways',
    author: 'Soybean',
    created: '2025-6-28 10:08:30',
    modified: 'almost 2 years ago',
    totalRuns: 0,
    image: 'https://img1.baidu.com/it/u=2808445797,599584361&fm=253&fmt=auto&app=120&f=JPEG?w=1422&h=800',
    defaultData: {
      nodes: [
        { id: 'node1', type: 'input', label: '上传文件', x: 100, y: 100 },
        { id: 'node2', type: 'converter', label: '转换格式', x: 300, y: 150 },
        { id: 'node3', type: 'output', label: '下载文件', x: 500, y: 100 },
        { id: 'node4', type: 'script', label: '后处理脚本', x: 300, y: 300 }
      ],
      edges: [
        { source: 'node1', target: 'node2', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node3', sourcePort: 'right', targetPort: 'left' },
        { source: 'node2', target: 'node4', sourcePort: 'bottom', targetPort: 'top' }
      ]
    }
  }
]

// 响应式数据
const searchQuery = ref('')
const sortOption = ref('newest')
const filteredWorkflows = ref(null)

const sortOptions = [
  { label: 'Sort by: Newest', value: 'newest' },
  { label: 'Sort by: Oldest', value: 'oldest' }
]

// 核心：从 localStorage 读取数据
const workflows = ref([])

// 初始化加载数据
const loadFromLocalStorage = () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    workflows.value = JSON.parse(saved)
  } else {
    workflows.value = defaultWorkflows
    saveToLocalStorage() // 初始化时写入默认数据
  }
}

// 保存到 localStorage
const saveToLocalStorage = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(workflows.value))
}

// 页面加载时初始化
onMounted(() => {
  loadFromLocalStorage()
})

// 展示逻辑：优先显示搜索结果，否则显示原始数据
const displayedWorkflows = computed(() => {
  const data = filteredWorkflows.value !== null ? filteredWorkflows.value : workflows.value
  return sortWorkflows(data)
})

// 按照当前排序选项排序
function sortWorkflows(list) {
  return [...list].sort((a, b) => {
    const dateA = new Date(a.created).getTime()
    const dateB = new Date(b.created).getTime()
    return sortOption.value === 'oldest' ? dateA - dateB : dateB - dateA
  })
}

// 搜索逻辑
function applySearch() {
  if (!searchQuery.value.trim()) {
    filteredWorkflows.value = null
    return
  }
  const query = searchQuery.value.toLowerCase()
  filteredWorkflows.value = workflows.value.filter(workflow =>
    workflow.title.toLowerCase().includes(query) ||
    workflow.description.toLowerCase().includes(query)
  )
}

function applySort() {
  // computed 会自动响应
}

// 创建逻辑
const showCreateModal = ref(false)
const createForm = ref({
  name: '',
  description: ''
})

const rules = {
  name: { required: true, message: '请输入名称', trigger: 'blur' },
  description: { required: true, message: '请输入描述', trigger: 'blur' }
}

const resetForm = () => {
  createForm.value = { name: '', description: '' }
}

const router = useRouter()
const formRef = ref()

const submitCreate = () => {
  formRef.value?.validate((res) => {
    if (res) return // 验证失败则返回

    // 生成新 ID
    const newId = workflows.value.length > 0
      ? Math.max(...workflows.value.map(w => w.id)) + 1
      : 1

    const now = new Date().toISOString().slice(0, 19).replace('T', ' ')
    const newWorkflow = {
      id: newId,
      title: createForm.value.name,
      description: createForm.value.description,
      author: 'Soybean', // 可扩展为动态用户
      created: now,
      modified: 'just now',
      totalRuns: 0,
      image: 'https://img1.baidu.com/it/u=2808445797,599584361&fm=253&fmt=auto&app=120&f=JPEG?w=1422&h=800',
      defaultData: {
        nodes: [],
        edges: []
      }
    }

    // 添加到列表
    workflows.value.unshift(newWorkflow) // 最新的在最前
    saveToLocalStorage() // 同步保存
    // 跳转
    router.push({
      path: '/process',
      query: { id: newWorkflow.id,name: newWorkflow.title, desc: newWorkflow.description }
    })

    // 重置表单和模态框
    resetForm()
    showCreateModal.value = false
  })
}

// 删除逻辑
const handleDeleteWorkflow = (id) => {
 workflows.value = workflows.value.filter(w => w.id !== id)
  saveToLocalStorage()
  // $message.success('项目已删除')
}
</script>

<style lang="scss" scoped>
.dashboard {
  background-color: #0a0e17;
  color: white;
  padding: 20px;
}

 .header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 20px;

  .n-input,
  .n-select {
    background-color: #1a1f29;
    color: white;
    border: none;
  }
  

  .n-button {
    margin-left: auto;
  }
}

:v-deep .header{
  //  .n-input__input-el{
  //   color: white;
  // }
} 
</style>