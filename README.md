<template>
  <div class="container">
    <!-- 添加笔记 -->
    <div class="input-area">
      <el-date-picker 
      type="date" 
      value-format="YYYY-MM-DD" 
      placeholder="选择日期" 
      class="full-width" 
      v-model="newDate"/>
      <el-input placeholder="标题" v-model="newTitle"/>
      <el-input type="textarea" rows="4" placeholder="内容" v-model="newContent"/>
      <el-button type="primary" @click="addNote">添加</el-button>
      <!-- 搜索 -->
      <el-input placeholder="搜索标题" class="search-box" clearable  v-model="searchKeyword"/>
      <!-- 列表 -->
      <el-table v-if="filteredNotes.length" :data="filteredNotes"
        border stripe 
        row-key="id" 
        class="mt">
        <el-table-column type="index" label="序号" width="60" />
        <el-table-column prop="title" label="标题" width="160" />

        <el-table-column label="内容摘要">
          <template #default="scope">
            <span v-if="scope && scope.row">
              {{
                scope.row.content.length > 20
                  ? scope.row.content.slice(0, 20) + '...'
                  : scope.row.content
              }}
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="date" label="日期" width="140" />
        <el-table-column label="操作" width="180">
          <template #default="scope">
            <el-button size="small" type="primary" @click="openEdit(scope.row)">
              编辑
            </el-button>
            <el-button size="small" type="danger" @click="deleteNote(scope.row.id)">
              删除
            </el-button>
          </template>
        </el-table-column>
      </el-table>
      <!-- 空状态 -->
      <el-empty v-else description="暂无笔记" />

      <!-- 编辑弹窗 -->
      <el-dialog title="编辑笔记" width="400px" v-model="editVisible">
        <el-input placeholder="标题" class="mb" v-model="editForm.title"/>
        <el-input type="textarea" rows="6" placeholder="内容" class="mb" v-model="editForm.content"/>
        <el-date-picker 
          type="date" 
          value-format="YYYY-MM-DD" 
          placeholder="选择日期"
          class="full-width" 
          v-model="editForm.date" />

        <template #footer>
          <el-button @click="editVisible = false">取消</el-button>
          <el-button type="primary" @click="saveEdit">保存</el-button>
        </template>
      </el-dialog>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'

// 1.状态：页面上会变的
/* 添加用 */
const newTitle = ref('')
const newContent = ref('')
const newDate = ref('')

/* 搜索 */
const searchKeyword = ref('')

/* 列表数据 */
const notes = ref([])

/* 编辑 */
const editVisible = ref(false)
const editForm = ref({ title: '', content: '', date: '' })
const editingIndex = ref(-1)


/* 初始化日期 */
const initDate = () => {
  const d = new Date()
  newDate.value = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(
    2,
    '0'
  )}-${String(d.getDate()).padStart(2, '0')}`
}

// 2.页面一进来做什么
onMounted(() => {
  initDate()
  const saved = localStorage.getItem('notepad')
  if (saved) {
    try {
      const parsed = JSON.parse(saved)
      if (Array.isArray(parsed)) {
        notes.value = parsed
      }
    } catch (e) {
      console.error('localStorage 数据解析失败', e)
    }
  }
})
// 3.派生状态computed(算出来的数据)
/* 搜索 */
const filteredNotes = computed(() => {
  const key = searchKeyword.value.trim().toLowerCase()
  if (!key) return notes.value
  return notes.value.filter(n =>
    n.title.toLowerCase().includes(key)
  )
})

// 4.监听watch(偷偷做的事)
// 本地持久化 页面刷新也不丢数据
watch(
  notes,
  val => localStorage.setItem('notepad', JSON.stringify(val)),
  { deep: true }
)

// 5.行为函数(用户点击按钮触发)
/* 添加 */
const addNote = () => {
  // trim()：防止只输入空格
  if (!newTitle.value.trim() || !newContent.value.trim()) {
    ElMessage.error('请填写标题和内容')
    return
  }

  // unshift：新笔记插在最前面（最新在上）
  notes.value.unshift({
    id: Date.now(),
    title: newTitle.value,
    content: newContent.value,
    date: newDate.value
  })

  newTitle.value = ''
  newContent.value = ''
  initDate()
  ElMessage.success('添加成功')
}

/* 删除 */
const deleteNote = id => {
  ElMessageBox.confirm('确定要删除吗？', '提示', { type: 'warning' }).then(() => {
    notes.value = notes.value.filter(n => n.id !== id)
    ElMessage.success('删除成功')
  })
}

/* 编辑 */
const openEdit = row => {
  editingIndex.value = notes.value.findIndex(n => n.id === row.id)
  editForm.value = { ...row }
  editVisible.value = true
}

// 保存
const saveEdit = () => {
  if (!editForm.value.title || !editForm.value.content) {
    ElMessage.error('标题和内容不能为空')
    return
  }

  notes.value[editingIndex.value] = { ...editForm.value }
  editVisible.value = false
  ElMessage.success('保存成功')
}

</script>

<style scoped>
.container {
  max-width: 800px;
  margin: auto;
  padding: 20px;
}

.input-area {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.full-width {
  width: 100%;
}

.search-box {
  margin: 15px 0;
}

.mt {
  margin-top: 20px;
}

.mb {
  margin-bottom: 10px;
}
</style>
# vue-notepad
# vue-notepad1
# vue-notepad1
