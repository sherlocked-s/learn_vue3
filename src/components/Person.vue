<template>
  <div class="person">
    <h2>{{ name }}</h2>
    <h2>{{ age }}</h2>
    <button @click="showTel">查看联系方式</button>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年龄</button>
  </div>
</template>

<script lang="ts">
  export default {
    name: 'Person',
    data() {
      return {
        name: '张三',
        age: 18,
        tel: '1234567890'
      }
    },
    methods: {
      showTel() {
        alert(`联系方式: ${this.tel}`);
      },
      changeName() {
        this.name = '李四';
      },
      changeAge() {
        this.age += 1;
      }
    }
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
