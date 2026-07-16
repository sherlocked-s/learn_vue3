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
    // vue2中是选项式（配置式）写法
    // data() {
    //   return {
    //     name: '张三',
    //     age: 18,
    //     tel: '1234567890'
    //   }
    // },
    // methods: {
    //   showTel() {
    //     alert(`联系方式: ${this.tel}`);
    //   },
    //   changeName() {
    //     this.name = '李四';
    //   },
    //   changeAge() {
    //     this.age += 1;
    //   }
    // },
    // setup是一个全新的配置项，值是函数
    setup() {
      // setup函数中可以使用Composition API
      // 这里可以定义响应式数据和方法
      // setup执行的时间比vue2里的beforeCreate和created早，所以在setup中不能使用this，this指向的是undefined

      // setup函数中定义的数据和方法是没有this的，直接使用变量名即可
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

      return { name, age, tel, ChangeName, ChangeAge, showTel };  // 返回的数据和方法可以在模板中使用

      // setup的返回值也可以是一个渲染函数，这个函数会在组件渲染时执行，返回的内容会作为组件的渲染结果
      // return function () {
      //   return "哈哈"
      // }

      // return () =>{
      //   return "哈哈"
      // }

      // return () =>"哈哈"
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
