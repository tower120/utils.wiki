class `utils::PureFunction<Ret, ...Args>`

defined in `PureFunction.h`

Need `std::function` to store pure-function?
`PureFunction` has size of a just one pointer (4bytes in 32bit; 8bytes in 64bit).

```C++
PureFunction<int(float,float)> fn;

fn = [](float f1, float f2){
    return f1+f2;
};

std::cout << fn(10,20);
```