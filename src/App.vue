<template>
  <!--html代码-->
  <div class="app">
    <h1>hello vue3</h1>
    <Person/>  <!-- 使用Person组件 -->
  </div>
</template>

<script lang="ts">
  import Person from './components/Person.vue'  // 引入Person组件
  // ts代码
  export default {
    name: 'App',  // 组件名称
    components: {
      Person  // 注册Person组件
    }
  }
</script>

<style>
/* CSS代码 */
  .app {
    background-color: #ddd;
    box-shadow: 0 0 10px;
    border-radius: 10px; 
    padding: 20px;
  }
</style>
