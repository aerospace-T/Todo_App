<!-- 所有可以重复使用的都可以被封装成组件。 -->
<script setup>
  import { defineProps, defineEmits } from 'vue';  // dp 用来定义传进来的变量; dee是引入进来的一个工具类，用来定义 emit 事件。
  
  const props = defineProps(['text']);
  const emit = defineEmits(['ok','fufu']);

  function send(){
    // emit('事件名'，参数);
    emit('ok','hello');
    emit('fufu','ruaruarua',123);
  }
</script>

<template>
  <div @click="send" class="button">{{ props.text }}</div>

</template>

<style scoped>
  .button{
    text-align: center;
    font-size: 24px;
    color: #ffff;               /* 设置字体颜色为白色 */
    line-height: 50px;            /* 设置竖向居中 */

    margin-bottom: 50px;
    border-radius: 20px 20px 20px 20px;
    width: 28%;
    height: 52px;
    background: linear-gradient(to right,
                rgb(113,65,168), rgba(44,114,251,1));
    
    cursor: pointer;              /* 鼠标放上去变成手 */
    user-select: none;            /* 无法选中复制 */
  }
</style>