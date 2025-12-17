<template>
  <div class="container">
    <NoteForm @add="handleAddNote" @search="searchKeyword = $event" />

    <NoteTable :notes="filteredNotes" @edit="openEdit" @delete="handleDeleteNote" />

    <EditDialog v-model:visible="editVisible" :note="editForm" @save="saveEdit" />
  </div>
  
</template>


<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import NoteForm from './components/NoteForm.vue'
import NoteTable from './components/NoteTable.vue'
import EditDialog from './components/EditDialog.vue'


/* 笔记数据（现在必须在父组件） */
const notes = ref([])
/* 搜索关键字 */
const searchKeyword = ref('')

const editingIndex = ref(-1)
const editForm = ref({ title: '', content: '', date: '' })
const editVisible = ref(false)


const handleAddNote = ({ title, content, date }) => {
  if (!title.trim() || !content.trim()) {
    ElMessage.error('请填写标题和内容')
    return
  }

  const noteDate = date || new Date().toISOString().split('T')[0]

  notes.value.unshift({
    id: Date.now(),
    title,
    content,
    date: noteDate
  })

  ElMessage.success('添加成功')
}


/* 搜索过滤 */
const filteredNotes = computed(() => {
  const key = searchKeyword.value.trim().toLowerCase()
  if (!key) return notes.value
  return notes.value.filter(n =>
    n.title.toLowerCase().includes(key)
  )
})

/* 本地存储 */
onMounted(() => {
  const saved = localStorage.getItem('notepad')
  if (saved) {
    try {
      notes.value = JSON.parse(saved)
    } catch (e) {
      console.error('localStorage 数据解析失败', e)
      notes.value = []
    }
  } else {
    notes.value = []
  }
})


watch(
  notes,
  val => localStorage.setItem('notepad', JSON.stringify(val)),
  { deep: true }
)

/* 编辑 */
const openEdit = row => {
  editingIndex.value = notes.value.findIndex(n => n.id === row.id)
  if (editingIndex.value < 0) return
  editForm.value = { ...row }
  editVisible.value = true
}


/* 删除 */
const handleDeleteNote = id => {
  ElMessageBox.confirm('确定要删除吗？', '提示', { type: 'warning' }).then(() => {
    notes.value = notes.value.filter(n => n.id !== id)
    ElMessage.success('删除成功')
  })
}

const saveEdit = (editedData) => {
  if (editingIndex.value < 0) return
  notes.value[editingIndex.value] = { ...editedData }
  ElMessage.success('保存成功')
}

</script>

<style scoped>
 .container {
   max-width: 800px;
   margin: 20px auto;
   padding: 10px;
 }
</style>