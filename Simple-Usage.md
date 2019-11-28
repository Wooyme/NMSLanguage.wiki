# Hello,World
create file `helloworld.nmsl`
```nmsl
// helloworld.nmsl
fn main(){
   println("Hello,World!");
}
```

run in the command line
```
nmsl helloworld.nmsl
```
output: 
```
Hello,World!
```

**Linux & MacOS only**

run in the command line  

```
nmsl <<< '
fn main(){
  println("Hello,World!");
}
'
```
*read source from stdin*

output: 
```
Hello,World!
```
