<template>
  <div class="person">
    <h1>情况三：监视【reactive】定义的【对象类型】数据</h1>
    <h2>姓名：{{ person.name }}，年龄：{{ person.age }}</h2>
    <button @click="changeName">修改姓名</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="changePerson">修改整个人</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { reactive,watch } from 'vue'
  let person = reactive({
    name: '张三',
    age: 18
  })

  function changeName() {
    person.name += '~'
  }

  function changeAge() {
    person.age += 1
  }

  function changePerson() {
    // 这里并不能整体修改，reactive定义的对象类型数据，不能整体修改，只能修改对象的属性值
    // person = {
    //   name: '王五',
    //   age: 25
    // }
    // 想修改需要用Object.assign()方法
    // 房子没变，换了壁纸和沙发
    Object.assign(person, {
      name: '王五',
      age: 25
    })
  }

  // 默认开启深度监视，且无法关闭
  watch(person, (newVal, oldVal) => {
    console.log('person对象发生了变化', newVal, oldVal)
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
