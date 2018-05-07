**C#中对于委托的理解**

初识委托这个概念，我觉得对于我来说，还是有一定的难度的，我们可以理解为“ 委托是一个类，它定义了方法的类型，使得可以将方法当作另一个方法的参数来进行传递，这种将方法动态地赋给参数的做法，可以避免在程序中大量使用IF-Else(Switch)循环语句，同时使得程序具有更好的扩展性 ”。

仿写我之前看过的一个例子，我也觉得这个例子是看懂委托的开端：

public delegate void MyDe();  //自定义一个委托
class program
{
    static void main(String [] args)
   {
      //1. 简单委托
     MyDe say1=sayHi;
     MyDe say2=new MyDe(sayHi);
     say1();
     say2();
}
    static void  sayHi()
   {
       Console.WriteLine("Hi World");
   }
}