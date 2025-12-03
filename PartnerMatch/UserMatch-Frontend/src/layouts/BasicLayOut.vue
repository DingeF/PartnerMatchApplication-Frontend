<script setup lang="ts">
import { ref } from "vue";
import { showToast } from "vant";
import Index from "../pages/Index.vue";
import Team from "../pages/Team.vue";

function onClickLeft() {
  alert("返回");
}
function onClickRight() {
  alert("按钮");
}

const active = ref("index");
function onChange(index: number) {
  showToast(`标签 ${index}`);
}
</script>

<template>
  <van-nav-bar
    title="标题"
    right="search"
    left-arrow
    @click-left="onClickLeft"
    @click-right="onClickRight"
  >
    <template #right>
      <!-- 插槽：自定义右侧内容 -->
      <van-icon name="search" size="18" />
    </template>
  </van-nav-bar>

  <div id="content">
    <template v-if="active==='index'">
      <Index />
    </template>
    <template v-if="active==='team'">
      <Team />
    </template>
  </div>

  <van-tabbar v-model="active" @change="onChange">
    <van-tabbar-item icon="home-o" name="index">主页</van-tabbar-item>
    <van-tabbar-item icon="search" name="team">队伍</van-tabbar-item>
    <van-tabbar-item icon="friends-o" name="person">个人</van-tabbar-item>
    <van-tabbar-item icon="setting-o" name="tag">标签</van-tabbar-item>
  </van-tabbar>
</template>

<style scoped></style>
