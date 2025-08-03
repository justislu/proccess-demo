<template>
  <n-layout has-sider style="height: 100vh; overflow: hidden">
    <!-- 左侧功能面板 -->
    <n-layout-sider width="250" bordered content-style="padding: 10px;">
      <n-h4>{{ processName }}</n-h4>

      <!-- 新增：保存和运行按钮 -->
      <div style="margin: 16px 0; display: flex; gap: 8px;">
        <n-button type="primary" size="small" @click="handleSave">
          保存
        </n-button>
        <n-button type="success" size="small" @click="handleRun">
          运行
        </n-button>
      </div>
      
      <n-spin :show="!isCanvasReady" size="small">
        <div class="node-list">
          <!-- 功能节点列表 -->
          <div 
            v-for="node in nodeTypes" 
            :key="node.id" 
            class="node-item" 
            :draggable="isCanvasReady"
            @dragstart="startDrag($event, node)"
          >
            {{ node.label }}
          </div>
        </div>
      </n-spin>
    </n-layout-sider>

    <!-- 中间画布 -->
    <n-layout>
      <div ref="graphContainer" class="canvas-container"></div>
    </n-layout>

    <!-- 右键菜单 -->
    <teleport to="body">
      <n-dropdown v-show="showContextMenu" :options="contextMenuOptions" :x="contextMenuX" :y="contextMenuY"
        trigger="manual" :show="showContextMenu" placement="bottom-start" @select="handleContextSelect"
        @clickoutside="() => (showContextMenu = false)" />
    </teleport>

    <!-- 编辑对话框 -->
    <n-modal v-model:show="showEditModal" title="编辑节点" preset="dialog">
      <n-input v-model:value="editText" :style="{ width: '200px' }" placeholder="请输入新名称" @keyup.enter="confirmEdit" />
      <template #footer>
        <n-button @click="showEditModal = false">取消</n-button>
        <n-button type="primary" @click="confirmEdit">保存</n-button>
      </template>
    </n-modal>
  </n-layout>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue';
import { Graph, Shape } from '@antv/x6';
import { useRoute, useRouter } from 'vue-router'
import {
  NLayout,
  NLayoutSider,
  NButton,
  NH4,
  NDropdown,
  NModal,
  NInput,
  useMessage,
  NSpin
} from 'naive-ui';

const graph = ref(null);
const graphContainer = ref(null);
const message = useMessage();

// 新增：画布初始化状态标记
const isCanvasReady = ref(false);

// 用于跟踪当前拖拽预览元素
let currentDragPreview = null;

// 节点类型配置
const nodeTypes = [
  { label: '细绳', type: 'input', color: '#e6f7ff', border: '#1890ff' },
  { label: '布尔值', type: 'boolean', color: '#f9f0ff', border: '#722ed1' },
  { label: '文件夹', type: 'folder', color: '#fff7e6', border: '#fa8c16' },
  { label: '文件', type: 'file', color: '#f6ffed', border: '#52c41a' },
  { label: '模块', type: 'module', color: '#e6f7ff', border: '#1890ff' },
  { label: '脚本', type: 'script', color: '#fffbe6', border: '#faad14' },
  { label: '私人脚本', type: 'privateScript', color: '#fff1f0', border: '#f5222d' },
  { label: '分离器', type: 'separator', color: '#f0f5ff', border: '#1890ff' },
  { label: '工具', type: 'tool', color: '#e6fffb', border: '#13c2c2' }
];

// 获取名称
const route = useRoute()
const router = useRouter()
const processName = route.query.name

const STORAGE_KEY = 'workflow_list'

// 自动命名计数器
const nodeCounter = {
  input: 0,
  boolean: 0,
  folder: 0,
  file: 0,
  module: 0,
  script: 0,
  privateScript: 0,
  separator: 0,
  tool: 0,
};

// 右键菜单状态
const showContextMenu = ref(false);
const contextMenuX = ref(0);
const contextMenuY = ref(0);
const selectedNode = ref(null);
const contextMenuOptions = [
  { label: '编辑', key: 'edit' },
  { label: '删除', key: 'delete' }
];

// 编辑模态框状态
const showEditModal = ref(false);
const editText = ref('');

// 默认展示的静态数据 - 改为空数据
const emptyData = {
  nodes: [],
  edges: []
};

const workflow = ref()

// 从 localStorage 读取所有工作流
const loadWorkflows = () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  return saved ? JSON.parse(saved) : []
}

// 保存回 localStorage
const saveWorkflows = (list) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(list))
}

// 格式化日期函数 (yyyy-MM-dd,HH:mm:ss)
const formatDateTime = (date) => {
  const pad = (num) => num.toString().padStart(2, '0');
  return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())},${pad(date.getHours())}:${pad(date.getMinutes())}:${pad(date.getSeconds())}`;
}

// 初始化：判断是新建还是编辑
onMounted(async () => {
  const id = Number(route.query.id)
  const name = route.query.name 
  const desc = (route.query.desc ) || '添加描述'

  const workflows = loadWorkflows()

  if (id && !isNaN(id)) {
    // 编辑已有项目
    const existing = workflows.find(w => w.id === id)
    if (existing) {
      workflow.value = { ...existing }
      console.log("加载编辑流程数据:", workflow.value)
    }
  }

  // 如果没找到已有项目，创建新项目
  if (!workflow.value) {
    const now = new Date();
    workflow.value = {
      id: id && !isNaN(id) ? id : 0, // 临时 ID，保存时生成
      title: name,
      description: desc,
      author: 'Soybean',
      created: formatDateTime(now),
      modified: formatDateTime(now),
      totalRuns: 0,
      image: 'https://img1.baidu.com/it/u=2808445797,599584361&fm=253&fmt=auto&app=120&f=JPEG?w=1422&h=800',
      // 新增流程使用空数据
      defaultData: emptyData
    }
    console.log("创建新流程:", workflow.value)
  }
  
  // 无论新增还是编辑，都初始化画布
  await initProcess();
})

// 保存逻辑
const saveWorkflow = () => {
  const now = new Date();
  const workflows = loadWorkflows()

  // 更新 modified 时间（使用新格式）
  workflow.value.modified = formatDateTime(now)

  const index = workflows.findIndex(w => w.id === workflow.value.id)

  if (index > -1) {
    // 更新已有
    workflows[index] = { ...workflow.value }
  } else {
    // 新增：生成新 ID
    const newId = workflows.length > 0
      ? Math.max(...workflows.map(w => w.id)) + 1
      : 1
    workflow.value.id = newId
    workflows.unshift(workflow.value) // 最新在前
  }

  saveWorkflows(workflows)
  window.$message?.success('保存成功')
  console.log("保存后的工作流:", workflow.value)
}

const initProcess = async () => {
  try {
    await nextTick();

    // 确保容器存在
    if (!graphContainer.value) {
      throw new Error("画布容器未找到");
    }

    const containerRect = graphContainer.value.getBoundingClientRect();

    // 创建自定义节点形状
    const CustomNode = Shape.Rect.define({
      zIndex: 1,
      attrs: {
        body: {
          stroke: '#8f8f8f',
          strokeWidth: 1,
          fill: '#ffffff',
          rx: 6,
          ry: 6,
        },
        label: {
          fontSize: 14,
          fill: '#333333',
        },
      },
      ports: {
        groups: {
          top: {
            position: 'top',
            attrs: {
              circle: {
                r: 4,
                magnet: true,
                stroke: '#C2C8D5',
                strokeWidth: 1,
                fill: '#fff'
              }
            }
          },
          right: {
            position: 'right',
            attrs: {
              circle: {
                r: 4,
                magnet: true,
                stroke: '#C2C8D5',
                strokeWidth: 1,
                fill: '#fff'
              }
            }
          },
          bottom: {
            position: 'bottom',
            attrs: {
              circle: {
                r: 4,
                magnet: true,
                stroke: '#C2C8D5',
                strokeWidth: 1,
                fill: '#fff'
              }
            }
          },
          left: {
            position: 'left',
            attrs: {
              circle: {
                r: 4,
                magnet: true,
                stroke: '#C2C8D5',
                strokeWidth: 1,
                fill: '#fff'
              }
            }
          }
        }
      }
    });

    graph.value = new Graph({
      container: graphContainer.value,
      width: containerRect.width,
      height: containerRect.height,
      grid: true,
      snapline: true,
      panning: true,
      mousewheel: true,
      selecting: {
        enabled: true,
        multiple: true,
      },
      connecting: {
        connector: 'rounded',
        connectionPoint: 'anchor',
        anchor: 'center',
        allowMulti: true,
        highlight: true,
        createEdge() {
          return new Shape.Edge({
            attrs: {
              line: {
                stroke: '#52c41a',
                strokeWidth: 2,
                targetMarker: {
                  name: 'block',
                  size: 6
                }
              }
            }
          })
        },
        validateConnection({ sourceCell, targetCell }) {
          if (sourceCell.id === targetCell.id) return false;
          return true;
        }
      },
      highlighting: {
        magnetAvailable: {
          name: 'stroke',
          args: {
            padding: 4,
            stroke: '#faad14'
          }
        }
      }
    });

    // 监听右键菜单
    graph.value.on('node:contextmenu', ({ e, node }) => {
      e.preventDefault();
      selectedNode.value = node;
      contextMenuX.value = e.clientX;
      contextMenuY.value = e.clientY;
      showContextMenu.value = true;
    });

    // ✅ 正确注册自定义节点
    Graph.registerNode('custom-node', CustomNode, true);

    // 加载数据：使用工作流中保存的数据
    console.log("初始化画布，加载数据:", workflow.value.defaultData)
    loadData(workflow.value.defaultData || emptyData);
    
    // 标记画布初始化完成
    isCanvasReady.value = true;
  } catch (error) {
    console.error("画布初始化失败:", error);
    message.error(`画布初始化失败: ${error.message}`);
    // 即使失败也标记为就绪，避免阻塞UI
    isCanvasReady.value = true;
  }
}

// 加载数据函数（通用）
function loadData(data) {
  // 清除计数器避免命名冲突
  Object.keys(nodeCounter).forEach(key => nodeCounter[key] = 0);

  // 如果没有数据，直接返回
  if (!data.nodes || data.nodes.length === 0) {
    console.log("无节点数据可加载");
    return;
  }

  console.log("加载节点数据:", data.nodes);

  // 创建所有节点，并为每个端口分配ID
  data.nodes.forEach(nodeData => {
    const config = nodeTypes.find(t => t.type === nodeData.type) || nodeTypes[0];
    
    // 更新计数器
    if (nodeData.type) {
      const counter = nodeCounter[nodeData.type] || 0;
      nodeCounter[nodeData.type] = counter + 1;
    }
    
    const label = nodeData.label || `${config.label}${String(nodeCounter[nodeData.type]).padStart(2, '0')}`;

    // 定义四个方向的端口并赋予唯一ID
    const portItems = [
      { id: `${nodeData.id}-top`, group: 'top' },
      { id: `${nodeData.id}-right`, group: 'right' },
      { id: `${nodeData.id}-bottom`, group: 'bottom' },
      { id: `${nodeData.id}-left`, group: 'left' }
    ];

    graph.value.addNode({
      id: nodeData.id,
      x: nodeData.x,
      y: nodeData.y,
      width: 100,
      height: 40,
      shape: 'custom-node',
      data: { type: nodeData.type }, // 保存类型用于后续编辑判断
      attrs: {
        body: {
          fill: config.color,
          stroke: config.border
        },
        label: {
          text: label,
          fill: '#333'
        }
      },
      ports: {
        items: portItems // 使用带ID的端口
      }
    });
  });

  // 如果没有边数据，直接返回
  if (!data.edges || data.edges.length === 0) {
    console.log("无边数据可加载");
    return;
  }

  console.log("加载边数据:", data.edges);

  // 创建连线，使用存储的完整端口ID
  data.edges.forEach(edge => {
    try {
      graph.value.addEdge({
        source: {
          cell: edge.source,
          port: edge.sourcePort // 直接使用存储的端口ID
        },
        target: {
          cell: edge.target,
          port: edge.targetPort // 直接使用存储的端口ID
        },
        attrs: {
          line: {
            stroke: '#52c41a',
            strokeWidth: 2,
            targetMarker: { name: 'block', size: 6 }
          }
        }
      });
    } catch (e) {
      console.error("添加边失败:", e);
    }
  });
}

// 拖拽创建节点
function startDrag(event, node) {
  // 确保画布已初始化
  if (!isCanvasReady.value) {
    event.preventDefault();
    message.warning("画布初始化中，请稍后再操作");
    return;
  }

  event.preventDefault(); // 阻止默认的拖拽行为

  // 防止重复创建预览元素
  if (currentDragPreview) {
    document.body.removeChild(currentDragPreview);
    currentDragPreview = null;
  }

  const dragNode = document.createElement('div');
  dragNode.innerText = node.label;
  dragNode.style.position = 'absolute';
  dragNode.style.zIndex = '9999'; // 确保在最上层
  dragNode.style.background = '#fff';
  dragNode.style.border = '1px solid #aaa';
  dragNode.style.padding = '4px 8px';
  dragNode.style.cursor = 'move';
  dragNode.style.boxShadow = '0 2px 4px rgba(0,0,0,0.2)'; // 增加阴影

  document.body.appendChild(dragNode);
  currentDragPreview = dragNode; // 记录当前预览元素

  function onMouseMove(e) {
    // 避免在移动过程中触发其他点击事件
    e.preventDefault();
    dragNode.style.left = `${e.pageX}px`;
    dragNode.style.top = `${e.pageY}px`;
  }

  function onMouseUp(e) {
    e.preventDefault();
    // 移除预览元素
    if (currentDragPreview && document.body.contains(currentDragPreview)) {
      document.body.removeChild(currentDragPreview);
    }
    currentDragPreview = null;

    // 清理事件监听
    document.removeEventListener('mousemove', onMouseMove);
    document.removeEventListener('mouseup', onMouseUp);
    document.removeEventListener('mouseleave', onMouseUp); // 鼠标移出窗口也结束拖拽

    // 双重检查画布是否准备好
    if (!graph.value || !isCanvasReady.value) {
      message.error("操作失败，画布未初始化完成");
      return;
    }

    // 检查是否在画布内释放
    const containerRect = graphContainer.value.getBoundingClientRect();
    if (
      e.clientX >= containerRect.left &&
      e.clientX <= containerRect.right &&
      e.clientY >= containerRect.top &&
      e.clientY <= containerRect.bottom
    ) {
      const x = e.clientX - containerRect.left;
      const y = e.clientY - containerRect.top;

      // 自动编号
      nodeCounter[node.type]++;
      const label = `${node.label}${String(nodeCounter[node.type]).padStart(2, '0')}`;
      
      // 生成唯一节点ID（时间戳+随机数）
      const nodeId = `node_${Date.now()}_${Math.floor(Math.random() * 1000)}`;
      
      // 创建四个端口并分配唯一ID
      const portItems = [
        { id: `${nodeId}-top`, group: 'top' },
        { id: `${nodeId}-right`, group: 'right' },
        { id: `${nodeId}-bottom`, group: 'bottom' },
        { id: `${nodeId}-left`, group: 'left' }
      ];

      graph.value.addNode({
        id: nodeId,
        x,
        y,
        width: 100,
        height: 40,
        label,
        shape: 'custom-node',
        data: { type: node.type },
        attrs: {
          body: {
            fill: node.color,
            stroke: node.border
          },
          label: {
            text: label,
            fill: '#333',
          }
        },
        ports: {
          items: portItems
        }
      });
    }
  }

  // 添加事件监听
  document.addEventListener('mousemove', onMouseMove);
  document.addEventListener('mouseup', onMouseUp);
  document.addEventListener('mouseleave', onMouseUp); // 鼠标移出窗口也结束拖拽
}

// 处理右键菜单选择
function handleContextSelect(key) {
  if (!selectedNode.value) return;

  if (key === 'edit') {
    // 修复：正确获取节点标签
    editText.value = selectedNode.value.attr('label/text') || '';
    showEditModal.value = true;
  } else if (key === 'delete') {
    graph.value.removeNode(selectedNode.value);
    message.success('节点已删除');
  }

  showContextMenu.value = false;
}

// 保存流程到本地
function handleSave() {
  if (!graph.value) {
    message.error('画布未初始化');
    return;
  }

  // 获取图中所有节点和边
  const nodes = graph.value.getNodes().map(node => ({
    id: node.id,
    x: node.position().x,
    y: node.position().y,
    width: node.size().width,
    height: node.size().height,
    label: node.attr('label/text') || '', // 使用正确的标签获取方式
    type: node.getData()?.type,
  }));

  const edges = graph.value.getEdges().map(edge => {
    // 获取源端口和目标端口的完整ID
    const sourcePortId = edge.getSourcePortId();
    const targetPortId = edge.getTargetPortId();
    
    return {
      id: edge.id,
      source: edge.getSourceCellId(),
      target: edge.getTargetCellId(),
      sourcePort: sourcePortId, // 存储完整端口ID
      targetPort: targetPortId  // 存储完整端口ID
    };
  });

  // 流程名称（从路由 query 获取，也可以允许用户修改）
  const name = processName || '未命名流程';

  // 构造保存数据
  const flowData = {
    name,
    nodes,
    edges,
    updatedAt: new Date().toISOString()
  };

  // 更新工作流数据
  workflow.value.defaultData = flowData;

  // 保存到工作流列表
  saveWorkflow();

  message.success(`流程 "${name}" 已保存到本地`);
}

// 运行流程（占位功能，你可以后续扩展）
function handleRun() {
  if (!graph.value) {
    message.error('画布未初始化');
    return;
  }
  
  // 简单提示，实际项目中可替换为真正的执行逻辑
  message.success("流程开始执行...");
}

// 确认编辑
function confirmEdit() {
  if (!selectedNode.value) return;

  // 检查是否有重复名称
  const newName = editText.value.trim();
  if (!newName) {
    message.warning('名称不能为空');
    return;
  }

  const labelExists = graph.value.getNodes().some((n) => {
    return (
      n !== selectedNode.value &&
      n.attr('label/text') === newName
    );
  });

  if (labelExists) {
    message.warning('已存在相同名称');
    return;
  }

  // 修复：使用正确的方式更新节点标签
  selectedNode.value.attr('label/text', newName);
  
  // 更新节点数据
  selectedNode.value.setData({
    ...selectedNode.value.getData(),
    label: newName
  });

  showEditModal.value = false;
  message.success('修改成功');
}
</script>

<style scoped>
.canvas-container {
  width: 100%;
  height: 100%;
  background-color: #1a1a1a;
  color: white;
}

.node-list {
  background-color: #1a1a1a;
  padding: 10px;
  border-radius: 5px;
}

.node-item {
  background-color: #333;
  color: white;
  padding: 8px;
  margin-bottom: 5px;
  border-radius: 4px;
  cursor: move;
}

.node-item:hover {
  background-color: #444;
}

.n-layout-sider {
  background-color: #1a1a1a !important;
  color: white !important;
}

.n-h4 {
  color: white !important;
}
</style>