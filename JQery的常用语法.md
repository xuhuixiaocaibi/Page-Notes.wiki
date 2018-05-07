JQuery语法是通过HTML元素，并对选取的元素执行操作。
基础语法： $（selector）. action ( )
               美元符号定义JQuery
               选择符（selector） “查询”和查找“HTML”元素
               JQuery的action( )执行对元素的操作

# id选择器
JQuery  #id选择器通过HTML元素的id属性选取指定的元素，页面中元素的id应该是唯一的，所以你要在页面中选取唯一的元素，需要通过#id选择器

$（document）. ready( )允许我们在文档完全加载后执行函数

hover( )方法用于模拟光标悬停事件
当鼠标移到元素上时，会触发指定的第一个函数（mouseenter）；
当鼠标移出元素这个元素时，会触发指定的第二个函数（mouseleave）
  $( “#p1”) . hover (function ( ){
       alert (“你进入p1”);
) };
  function( ){
        alert( "你离开p1");
}

JQuery获取内容和属性

JQuery  DOM
DOM=Domcument   Object  Model    文档对象类型

获得内容  text（），  html（） 以及 val（）

text（）设置或返回所选元素的文本内容
html（） 设置或返回所选元素的内容
val（）设置或返回表单字段的值

text（）， html（）以及val（）的回调函数
回调函数有两个参数：被选元素列表中当前元素的下标，以及原始值

获得属性  attr（）用于获取属性值

