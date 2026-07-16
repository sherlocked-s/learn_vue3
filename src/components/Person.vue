<template>
  <div class="person">
    <h2>{{ name }}</h2>
    <h2>{{ age }}</h2>
    <button @click="showTel">查看联系方式</button>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年龄</button>
  </div>
</template>

<!-- <script lang="ts">
  export default {
    name: 'Person'
  }
</script> -->

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person123'
  })

  // 数据
  // 注意：这里的name、age、tel是普通变量，不是响应式数据，如果需要响应式数据，需要使用ref或者reactive
  let name = '张三';
  let age = 18;
  let tel = '1234567890';

  // 方法
  function ChangeName() {
    name = '李四';  // name值改了，但不是响应式的
  }

  function ChangeAge() {
    age += 1;
  }

  function showTel() {
    alert(`联系方式: ${tel}`);
  }
</script>

<style scoped>
  .person {
    background-color: skyblue;
    box-shadow: 0 0 10px;
    border-radius: 10px; 
    padding: 20px;
  }
  button {
    margin-right: 0 5px;
  }
</style>
