## 函数
```
//创建函数
fn addAll(x,y,z){
  return x+y+z;
}
//调用函数
a = addAll(1,2,3); // a = 6;
//函数作为变量
x = addAll;
y = x(1,2,3); // y = 6;
//函数作为参数
fn doSomething(x,y,callback){
  callback(x+y);
}
fn callback1(z){
  println(z);
}
fn main(){
  doSomething(1,2,callback1); // 打印3;
}
```
main为主函数，是程序的起点。
## Lambda
```
//创建lambda
a = {x,y: return x+y;};
b = a(1,2); // b = 3;
//lambda作为参数
fn doSomething(x,y,callback){
  return callback(x,y);
}
...
c = doSomething(1,2,a); // c = 3;
//lambda作用域
a = 1;
b = {x:1,y:2};
c = {:
  println(a); 
  println(b.x+b.y);
  a = 2;
  b.x = 2;
};
c();
println(a);
println(b.x);
```
打印结果为:
```
1
3
1
2
```
因为lambda中的上下文是从外部上下文中复制的，及重新赋值lambda中的变量不会影响外部，但是对于外部数组和组合的修改是有效的。
## 在组合中使用Lambda
娜美通过在组合中使用lambda来实现类似面向对象的功能
```
//创建组合
student1 = {name:"Bob",age:24,say:{self:println("I'm "+self.name+",my age is "+self.age);}};
student1.say(); // 打印"I'm Bob,my age is 24";
```
组合中的函数或lambda在被调用的时候第一个参数会传入组合本身，参数名任意。