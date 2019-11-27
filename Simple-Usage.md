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

*Linux & MacOS only*
```
nmsl <<< '
fn main(){
  println("Hello,World!");
}
'
```