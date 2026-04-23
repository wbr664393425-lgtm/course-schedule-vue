<template>
  <div class="layout-padding">
    <div class="layout-padding-auto layout-padding-view">
      <el-card shadow="hover" class="home-card">
        <template #header>
          <span>欢迎使用通用管理脚手架</span>
        </template>
        <p>当前项目已裁剪为通用后台基础能力，可在此基础上继续扩展业务模块。</p>
      </el-card>
    </div>
  </div>
</template>

<script setup lang="ts" name="home"></script>

<style scoped lang="scss">
.home-card {
  max-width: 900px;
}
</style>
