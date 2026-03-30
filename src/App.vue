<!-- 前端代码通过 HTTP 协议向后端发起请求，
     发送 HTTP 请求需要工具，比如 axios。
     一般来说后端代码会封装成一个接口地址，访问之时就执行之，然后返回一些数据。-->
<!-- 前端代码中需要用 axios 传入接口和请求方法，这样就可以拿到（get）数据了；
     如果需要传参数，就需要把方法改成 post（邮寄），增加一个 data 属性，把参数放里面就行。 -->

<script setup>
  import { ref } from 'vue';                          // 导入这个 ref 才能在vue 中创建变量。
  import axios from 'axios';                          // 引入 axios，可以使用了。（在此之前需要安装 axios 包）
  get_list();
  
  // value 和输入框双向绑定用来获取用户输入的值。
  const value = ref('');
  // console.log(value.value)  在 script 标签里访问变量的值需要加 .value；在 template 里访问则不用。

  // 数组中的每一项都是一个对象，每个对象都有两个属性，一个标志事项是否完成，一个显示事项内容。
  const list = ref([]);

async function get_list(){                            // 这是一个异步函数，需要“查询”接口。
  const res = await axios({                           // 发起请求。
    url: 'https://qbra2dmoug.sealoshzh.site/get_list',// 创建接口，形式为字符串。
    method: 'GET',                                    // 请求方法为 GET。
                                                      // 不需要传任何参数，所以不用写 data 元素。
  });
  list.value = res.data.list;                         // 把返回的 list 数组赋值给页面中的 list。
  console.log(res);
}
async function add(){                                 // 需要“增加”接口。
  await axios({
    url: 'https://qbra2dmoug.sealoshzh.site/add_item',
    method: 'POST',                                   // 请求方法为 POST。
    data: { value: value.value, isCompleted: false },
  });
  get_list();                                         // 添加之后重新获取列表，这样就可以实现刷新功能。
  value.value = ''
}
async function update(id){                            // 需要 id，这个 id 是 get_list() 返回的数据，具有唯一性；需要“修改”接口。
  await axios({
    url: 'https://qbra2dmoug.sealoshzh.site/update_list',
    method: 'POST',
    data: { id, }, 
  });
  get_list();                                         // 添加之后重新获取列表，这样就可以实现刷新功能。
}
async function del(id){                               // 删除函数也需要一个 id，需要“删除”接口。
  await axios({
    url: 'https://qbra2dmoug.sealoshzh.site/delete_item',
    method: 'POST',
    data: { id: id }, 
  });
  get_list();
}


</script>

<template><!-- 元素的排列方式是从左往右，从上往下，从外往内的。 -->
  <div class="bigbox">
    <!-- Todo App 的标题 -->
    <div class="title">???'s Todo App</div>

    <!-- Todo App 的输入框和按钮 -->
    <div class="input_and_button">
      <input v-model="value" @keyup.enter="add" 
             class="input" type="text" placeholder="add a todo"> <!-- placeholder 是一个占位符 -->
      <div @click="add" class="button">add todo</div>
    </div>
    <!-- v-model 表示双向绑定，这样 value 的值就可以实时显示在 input 框里了。 -->
    <!-- @keyup.enter 使得按下回车键时就会调用 add_item 函数，与点击按钮效果一样。 -->
    <!-- 监听点击事件并调用 add_item 函数：@click="add_item"。鼠标移入、移出等事件也可以用 @ 来监听。 -->

    <!-- 用户可以添加的项目 -->
    <!-- 使用 v-for 打印 list里的项目。 -->
    <div v-for="(item, index) in list" :class="[item.isCompleted ? 'completed' : 'item']"> <!-- :表示动态绑定类名，这样类名就不是写死的。 -->
      <div>
        <!-- Todo App 的单选框 -->
        <input @click="update(item._id)" v-model="item.isCompleted" class="checkbox" type="checkbox">
        <!-- 项目的内容，span默认是横着排的。 -->
        <span class="name">{{ item.value }}</span>
      </div>
      <!-- 删除项目 -->
      <div @click="del(item._id)" class="del">del</div>
    </div>

  </div>

</template>

<style scoped>
  .checkbox{
    margin-right: 5px;
  }

  .completed{
    width: 80%;
    height: 50px;
    margin: 8px auto;
    padding: 16px;
    box-sizing: border-box;
    border-radius: 20px;
    box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;

    display: flex;
    opacity: 0.4;                     /* 设置透明度为0.4 */
    text-decoration: line-through;    /* 添加横线效果 */
    justify-content: space-between;
    align-items: center;
  }

  .del{
    color: red;
  }

  .name{
    color: black;
  }
  
  .item{
    width: 80%;
    height: 50px;
    margin: 8px auto;
    box-sizing: border-box;
    padding: 16px;
    border-radius: 20px;
    /* 给盒子加阴影 */
    box-shadow: rgba(149, 157, 165, 0.2) 0 8px 20px;

    display: flex;
    align-items: center;               /* 盒子元素垂直居中 */
    justify-content: space-between;    /* 自动平分盒子空间 */
  }

  .button{
    text-align: center;
    font-size: 14px;
    color: #ffff;               /* 设置字体颜色为白色 */
    line-height: 50px;            /* 设置竖向居中 */

    border-radius: 0 20px 20px 0;
    width: 20%;
    height: 52px;
    background: linear-gradient(to right,
                rgb(113,65,168), rgba(44,114,251,1));
    
    cursor: pointer;              /* 鼠标放上去变成手 */
    user-select: none;            /* 无法选中复制 */
  }

  .input{
    border: 1px solid #dfe1e5;  /* 1px粗，实线，灰色边框 */
    outline: none;                /* 点击无黑框出现 */
    border-radius: 20px 0 0 20px;
    padding-left: 15px;
    margin-bottom: 20px;

    width: 60%;
    height: 50px;
  }

  .input_and_button{
    display: flex;        /* 使内部元素横着排 */
    justify-content: center;
    margin-top: 20px;
  }

  .title{
    font-size: 30px;      /* 字的尺寸 */
    font-weight: 700;     /* 自重 */
    text-align: center;   /* tac：文本居中。 */
    color: black;
  }

  .bigbox{
    box-sizing: border-box;
    margin-top: 40px;
    margin-left: 1%;
    padding-top: 30px;

    width: 98%;
    height: 500px;
    background: #ffffff;
    border-radius: 5px;
  }

</style>
