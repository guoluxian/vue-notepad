 <!-- 添加 + 搜索 -->
<template>
    <!-- 添加笔记 -->
    <div class="input-area">
        <el-date-picker 
            type="date" 
            value-format="YYYY-MM-DD" 
            placeholder="选择日期" 
            class="full-width"
            v-model="date" 
        />

        <el-input placeholder="标题" v-model="title" />
        <el-input 
            type="textarea" 
            rows="4" 
            placeholder="内容" 
            v-model="content" />
        <el-button type="primary" @click="submit">添加</el-button>
        <!-- 搜索 -->
        <el-input 
            placeholder="搜索标题" 
            class="search-box" 
            clearable 
            v-model="keyword" />
    </div>
</template>

<script setup>
/* eslint-disable no-undef */
import { ref, watch, onMounted } from 'vue'

/* 通知父组件 */
const emit = defineEmits(['add', 'search'])

/* 表单状态 */
const title = ref('')
const content = ref('')
const date = ref('')
const keyword = ref('')

/* 初始化日期 */
const initDate = () => {
    const d = new Date()
    date.value = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(
        2,
        '0'
    )}-${String(d.getDate()).padStart(2, '0')}`
}

onMounted(initDate)


/* 点击添加 */
const submit = () => {
    emit('add', {
        title: title.value,
        content: content.value,
        date: date.value
    })

    title.value = ''
    content.value = ''
    initDate()
}

/* 搜索变化同步给父组件 */
watch(keyword, val => {
    emit('search', val)
})
</script>

<style scoped>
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
</style>