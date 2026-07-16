<template>
  <div class="person">
    <!-- 模板里会自动调用value -->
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

  import { ref } from 'vue'

  // 数据
  // 想让谁是响应式的，就用ref包裹起来
  // ref是一个函数，返回一个响应式的对象
  let name = ref('张三');
  let age = ref(18);
  let tel = '1234567890';

  // console.log(name);
  // console.log(age);
  // console.log(tel);

  // 方法
  function ChangeName() {
    name.value = '李四';  // 修改响应式数据的值，需要通过.value来修改
  }

  function ChangeAge() {
    age.value += 1;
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
