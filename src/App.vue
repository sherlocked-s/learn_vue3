<template>
  <!--html代码-->
  <!-- vue3里面可以有多个根标签 -->
    <Person/>  <!-- 使用Person组件 -->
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

