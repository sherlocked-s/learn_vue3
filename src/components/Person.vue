<template>
  <div class="person">
    <h1>情况四：监视ref或reactive定义的【对象类型】数据中的【某个属性】，注意点如下：</h1>
    <h1>1.若该属性值不是【对象类型】，需要写成函数形式</h1>
    <h1>2.若该属性值依然是【对象类型】，可直接编，也可写成函数，不过建议写成函数</h1>
    <h2>姓名：{{ person.name }}，年龄：{{ person.age }}</h2>
    <h2>汽车：{{ person.car.c1 }}，{{ person.car.c2 }}</h2>
    <button @click="changeName">修改姓名</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="changeC1">修改第一台车</button>
    <button @click="changeC2">修改第二台车</button>
    <button @click="changeCar">修改整个车</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { reactive,watch } from 'vue'

  // 数据
  let person = reactive({
    name: '张三',
    age: 18,
    car: {
      c1: '宝马',
      c2: '奔驰'
    }
  })

  // 方法
  function changeName() {
    person.name += '~'
  }

  function changeAge() {
    person.age += 1
  }

  function changeC1() {
    person.car.c1 = '奥迪'
  }

  function changeC2() {
    person.car.c2 = '大众'
  }

  function changeCar() {
    // 这里是可以整体修改car的
    person.car = {c1: '雅迪', c2: '爱玛'}
  }

  // watch(()=>{return person.name}, (newVal, oldVal)=>{
  //   console.log('person的name变化了', newVal, oldVal)  // person的name变化了 张三~ 张三
  // })

  // getter函数里的return和{}可以省略
  // watch(()=> person.name, (newVal, oldVal)=>{
  //   console.log('person的name变化了', newVal, oldVal)  // person的name变化了 张三~ 张三
  // })

  // watch(person.car, (newVal, oldVal)=>{
  //   console.log('person.car变化了', newVal, oldVal)  // 只能监视到c1和c2的变化，监视不到整个车，不是原来的car了
  // })

  // watch(()=>person.car, (newVal, oldVal)=>{
  //   console.log('person.car变化了', newVal, oldVal)  // 此时监视的是对象的地址值，整个car能监视到，c1和c2的变化监视不到
  // })

  // 终极方案
  watch(()=>person.car, (newVal, oldVal)=>{
    console.log('person.car变化了', newVal, oldVal)  // 开启深度监视，就能把所有都监视到
  }, {deep: true})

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
