create file `helloworld.nmsl`
```nmsl
// helloworld.nmsl
fn main(){
   println("Hello,World!");
}
```
run in command line
```
nmsl helloworld.nmsl
```

**Linux & MacOS only**

run in command line  

*read from stdin*
```
nmsl <<< '
fn main(){
  println("Hello,World!");
}
'
```