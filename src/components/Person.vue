<template>
  <div class="person">
    <h1>情况一：监视【ref】定义的【基本类型】数据</h1>
    <h2>当前求和为{{ sum }}</h2>
    <button @click="changeSum">点我sum+1</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { ref,watch } from 'vue'
  // 数据
  let sum = ref(0)

  // 方法
  function changeSum() {
    sum.value++
  }

  // 监视
  // 注意：sum是一个ref对象，监视时需要直接传入sum，而不是sum.value
  // 返回值是一个函数，调用该函数可以停止监视
  const stopWatch = watch(sum, (newVal, oldVal) => {
      console.log('sum发生了变化', newVal, oldVal)
      if (newVal >= 10) {
        stopWatch() // 停止监视
      }
    })
  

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
  li {
    font-size: 20px;
  }
</style>
