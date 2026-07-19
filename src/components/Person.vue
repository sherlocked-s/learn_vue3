<template>
  <div class="person">
    <h1>情况二：监视【ref】定义的【对象类型】数据</h1>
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

  import { ref,watch } from 'vue'
  let person = ref({
    name: '张三',
    age: 18
  })

  function changeName() {
    person.value.name += '~'
  }

  function changeAge() {
    person.value.age += 1
  }

  function changePerson() {
    person.value = {
      name: '王五',
      age: 25
    }
  }

  // 情况二：监视【ref】定义的【对象类型】数据，监视的是对象的地址值，若想监视对象内部属性的变化，需要手动开启深度监视
  // watch的第一个参数：被监视的数据
  // watch的第二个参数：回调函数
  // watch的第三个参数：配置对象（deep、immediate）
  watch(person, (newVal, oldVal) => {
    console.log('person对象发生了变化', newVal, oldVal)
  }, { deep: true, immediate: true })  // deep: true表示开启深度监视，immediate: true表示立即执行一次
  // 监视对象内部属性的变化时，newVal和oldVal是一样的，都是新的值，所以实际开发中，监视对象内部属性的变化时，一般不使用newVal和oldVal，而是直接使用person.value来获取最新的值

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
