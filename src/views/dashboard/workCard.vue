<template>
  <n-card
    embedded
    hoverable
    class="workflow-card"
    :bordered="false"
    style="background-color: #1a1f29; color: white; position: relative;"
    title=""
  >
    <!-- 右上角下拉菜单 -->
    <div class="menu-top">
      <n-dropdown trigger="hover" :options="menuOptions" @select="handleMenuSelect">
        <n-button size="small" quaternary>操作</n-button>
      </n-dropdown>
    </div>

    <!-- 封面图 -->
    <template #cover>
      <img :src="workflow.image" alt="Workflow Image" class="workflow-image" />
    </template>

    <!-- 内容 -->
    <h3>{{ workflow.title }}</h3>
    <p class="description">{{ workflow.description }}</p>
    <div class="details">
      <span>Author: {{ workflow.author }}</span><br />
      <span>Created: {{ workflow.created }}</span><br />
      <span>Modified: {{ workflow.modified }}</span><br />
      <span>Total Runs: {{ workflow.totalRuns }}</span>
    </div>
  </n-card>
</template>

<script lang="ts" setup>
import { defineProps, computed } from 'vue'
import { NDropdown, NButton, useMessage, useDialog } from 'naive-ui'
import { useRouter } from 'vue-router'

// 接收父组件传入的 workflow 数据
const props = defineProps({
  workflow: {
    type: Object,
    required: true
  }
})

// 定义事件（向父组件发射）
const emit = defineEmits(['delete'])

// 依赖注入
const message = useMessage()
const dialog = useDialog()
const router = useRouter()

// 动态生成菜单（将 workflow.id 传入 delete 操作）
const menuOptions = computed(() => [
  {
    label: '编辑',
    key: `edit-${props.workflow.id}`
  },
  {
    label: '删除',
    key: `delete-${props.workflow.id}`,
    props: {
      style: {
        color: '#ff4d4f'
      }
    }
  }
])

// 菜单选择处理
const handleMenuSelect = (key: string) => {
  const [action, idStr] = key.split('-')
  const id = Number(idStr)

  if (action === 'edit') {
    message.info(`编辑项目: ${props.workflow.title}`)
    router.push({
      path: '/process',
      query: { name: props.workflow.title,id:props.workflow.id,desc:props.workflow.description, }
    })
  } else if (action === 'delete') {
    // 弹出确认框
    dialog.warning({
      title: '确认删除',
      content: `确定要删除项目 "${props.workflow.title}" 吗？此操作不可恢复。`,
      positiveText: '删除',
      negativeText: '取消',
      onPositiveClick: () => {
        emit('delete', id) // 将 ID 传回父组件
        message.success('项目已删除')
      },
      onNegativeClick: () => {
        message.info('取消删除')
      }
    })
  }
}
</script>

<style lang="scss" scoped>
.workflow-card {
  border-radius: 15px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.3);
  }
}

.menu-top {
  position: absolute;
  right: 12px;
  top: 12px;
  z-index: 10;
  background-color: rgba(0, 0, 0, 0.4);
  border-radius: 6px;
  padding: 2px;

  .n-button {
    color: white;
    font-size: 12px;
  }

  .n-button:hover {
    color: #646cff;
  }
}

.workflow-image {
  width: 100%;
  height: 120px;
  object-fit: cover;
  border-top-left-radius: 15px;
  border-top-right-radius: 15px;
}

.description {
  color: #b0b3c0;
  margin-bottom: 12px;
  font-size: 14px;
  line-height: 1.4;
}

.details {
  color: #9aa0b0;
  font-size: 13px;
  line-height: 1.6;
}
</style>