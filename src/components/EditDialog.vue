<!-- 编辑弹窗 -->
<template>
    <el-dialog 
        title="编辑笔记" 
        width="400px" 
        :model-value="visible" 
        :destroy-on-close="true"
        @close="emit('update:visible', false)">>
        <el-input placeholder="标题" class="mb" v-model="form.title" />
        <el-input type="textarea" rows="6" placeholder="内容" class="mb" v-model="form.content" />
        <el-date-picker type="date" value-format="YYYY-MM-DD" placeholder="选择日期" class="full-width"
            v-model="form.date" />

        <template #footer>
            <el-button @click="cancel">取消</el-button>
            <el-button type="primary" @click="save">保存</el-button>
        </template>
    </el-dialog>
</template>

<script setup>
/* eslint-disable no-undef */
import { reactive, watch } from 'vue'
import { ElMessage } from 'element-plus'

const props = defineProps({
    visible: { type: Boolean, required: true },
    note: { type: Object, required: true }
})

const emit = defineEmits(['update:visible', 'save'])

const form = reactive({
    title: '',
    content: '',
    date: ''
})

// 监听父组件 note 变化，把数据复制到本地 form
watch(
    () => props.note,
    (newVal) => {
        form.title = newVal.title
        form.content = newVal.content
        form.date = newVal.date
    },
    { immediate: true }
)

const cancel = () => emit('update:visible', false)

const save = () => {
    if (!form.title.trim() || !form.content.trim()) {
        ElMessage.error('标题和内容不能为空')
        return
    }
    emit('save', { ...form })
    emit('update:visible', false)
}
</script>

<style scoped>
.el-table {
    max-height: 400px;
}

.mb {
    margin-bottom: 10px;
}

.full-width {
    width: 100%;
}
</style>
