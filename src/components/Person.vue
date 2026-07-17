<template>
  <div class="person">
    <h2>汽车信息：一辆{{ car.brand }}车，价值{{ car.price }}元</h2>
    <button @click="changeBrand">修改汽车的品牌</button>
    <button @click="changePrice">修改汽车的价格</button>
    <button @click="changeCar">修改汽车</button>
    <hr />
    <h2>计算总和：{{ sum }}</h2>
    <button @click="changeSum">点我sum加一</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { ref,reactive } from 'vue'

  // 数据
  // 如果将一个对象赋值给ref，那么这个对象将通过reactive（）转为具有深层次响应式的对象
  // 使用规则：
  // 1. 如果是基本类型，使用ref
  // 2. 如果是对象类型，层级不深，使用ref、reactive都可以
  // 3. 如果是对象类型，层级深，使用ref
  let car = ref({
    brand: '奔驰',
    price: 1000000
  })
  let sum = ref(0)

  // 方法
  function changePrice() {
    car.value.price += 100000
}

  function changeBrand() {
    car.value.brand = '宝马'
  }

  // reactive重新分配一个新对象，会失去响应式
  function changeCar() {
    // car = {
    //   brand: '奥迪',
    //   price: 800000
    // }  // 不更新

    // car = reactive({
    //   brand: '奥迪',
    //   price: 800000
    // })  // 不更新

    // Object.assign(car, {
    //   brand: '奥迪',
    //   price: 800000
    // })  // 更新 reactive

    car.value = {
      brand: '奥迪',
      price: 800000
    }  // 更新 ref
  }

  function changeSum() {
    sum.value++
    // sum = ref(9)  // 不行，不能越过value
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
