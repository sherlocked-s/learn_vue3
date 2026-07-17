<template>
  <div class="person">
    <h2>汽车信息：一辆{{ car.brand }}车，价值{{ car.price }}元</h2>
    <button @click="changePrice">修改汽车的价格</button>
    <br>
    <h2>游戏列表：</h2>
    <ul>
      <li v-for="game in games" :key="game.id">{{ game.name }}</li>
    </ul>
    <button @click="changeFirstGame">修改第一个游戏的名字</button>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { ref } from 'vue'

  // 数据
  // 如果将一个对象赋值给ref，那么这个对象将通过reactive（）转为具有深层次响应式的对象
  let car = ref({
    brand: '奔驰',
    price: 1000000
  })

  let games = ref([{
    name: '王者荣耀',
    id: '01'
  }, {
    name: '英雄联盟',
    id: '02'
  }, {
    name: '和平精英',
    id: '03'
  }])

  // 方法
  function changePrice() {
    car.value.price += 100000
  }

  function changeFirstGame() {
    games.value[0]!.name = '原神'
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
