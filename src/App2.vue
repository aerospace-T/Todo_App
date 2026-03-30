<script setup>
  import { ref } from 'vue';
  import mybutton from './components/button.vue'

  const boxes = ref([])

  function print(str){
    console.log(str)
  }
  function add(){
    boxes.value.push({ text: 'only Apple can do' });
  }


</script>

<template>
  <mybutton @ok="print" text="nihao"></mybutton>
  <mybutton @fufu="print" text="nihao"></mybutton>

  <mybutton @ok="add" text="wow"></mybutton>
  <div v-for="(item,index) in boxes" class="new_box">{{ item.text }}</div>

</template>

<style scoped>
  .new_box{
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