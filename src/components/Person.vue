<template>
  <div class="person">
    姓：<input type="text" v-model="firstName"> <br>
    名：<input type="text" v-model="lastName"> <br>
    <button @click="changeFullName">将全名改为li-si</button>
    全名：<span>{{ fullName }}</span>
  </div>
</template>

<script setup lang="ts">
  // vue3.3+
  defineOptions({
    name: 'Person'
  })

  import { ref,computed } from 'vue'
  let firstName = ref('张')
  let lastName = ref('三')

  // 计算属性的特点：只要依赖的响应式数据发生变化，计算属性就会重新计算，有缓存
  // 方法没有缓存
  // 这么定义的fullName是一个计算属性，且是只读的
  // let fullName = computed(() => {
  //   return firstName.value + lastName.value
  // })

  // 这么定义的fullName是一个计算属性，且可读可写
  // fullName也是ref类型的响应式数据，fullName.value就是计算属性的值
  let fullName = computed({
        get() {
          return firstName.value + lastName.value
        },
        set(newValue) {
          console.log(newValue)
          const [str1, str2] = newValue.split('-')
          firstName.value = str1
          lastName.value = str2
        }
      })

  function changeFullName() {
    fullName.value = 'li-si' // 计算属性是只读的，不能直接赋值，需要有set方法才可以赋值
    // 上面这行代码引起了fullName的set方法执行，打印了li-si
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
