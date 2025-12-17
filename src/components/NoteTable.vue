<!-- 表格 -->
<template>
    <!-- 列表 -->
    <el-table 
        v-if="notes.length" 
        :data="notes" 
        border 
        stripe 
        row-key="id" 
        class="mt"
    >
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
                <el-button 
                    size="small" 
                    type="primary" 
                    @click="$emit('edit', scope.row)"
                    >
                    编辑
                </el-button>
                <el-button 
                    size="small" 
                    type="danger" 
                    @click="$emit('delete', scope.row.id)">
                    删除
                </el-button>
            </template>
        </el-table-column>
    </el-table>
    <!-- 空状态 -->
    <el-empty v-else description="暂无笔记" />
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
    notes: {
        type: Array,
        required: true
    }
})

defineEmits(['edit', 'delete'])
</script>

<style scoped>
.mt {
    margin-top: 20px;
}
</style>