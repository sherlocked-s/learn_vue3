<template>
  <div class="person">
    <h2>姓名：{{ person.name }},{{ nameRef }}</h2>
    <h2>年龄：{{ person.age }}</h2>
    <button @click="changeName">修改姓名</button>
    <button @click="changeAge">修改年龄</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { reactive,toRefs,toRef } from 'vue'

  // 数据
  let person = reactive({
    name: '张三',
    age: 18
  })

  // 数据解构，此时解构出来的name和age是普通变量，不是响应式的
  // let { name, age } = person
  // console.log(name, age) // 张三 18
  // 使用toRefs解构，解构出来的name和age是响应式的
  // 并且下面的方法中修改name和age时，把Person里的name和age也改变了
  let { name, age } = toRefs(person)
  let nameRef = toRef(person, 'name')

  // 方法
  function changeName() {
    name.value += '~'
  }
  
  function changeAge() {
    age.value += 1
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
  li {
    font-size: 20px;
  }
</style>
