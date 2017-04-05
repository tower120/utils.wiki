class `utils::StackMemory<int maxSize, class BaseClass = void>`

defined in `StackMemory.h`

Allows to store heap allocated object on stack (aka small buffer optimisation).
```C++
StackMemory<maxSize> memory;
StackMemory<maxSize, BaseClass> memory;     // provide additional type safety

memory.emplace<ConcreteClass>(arg1, arg2);

BaseClass& base         = memory.get();
ConcreteClass& concrete = memory.get<ConcreteClass>();
```

Example:
```C++

struct Runnable{
   virtual void run() = 0;
};

struct Widget{
    utils::StackMemory<40, Runnable> beforeDraw;
    // instead of:
    // Runnable* beforeDraw;

    template<class Callback>
    void registerCallback(Callback callback){
       struct BeforeDraw : Runnable {
           Callback callback;
           BeforeDraw(Callback callback) : callback(callback){}

           virtual void run() override{
              callback();
           }
       };
       beforeDraw.emplace<BeforeDraw>(callback);
 
       // instead of this:
       // beforeDraw = new BeforeDraw(callback);
    }

    void draw(){
       beforeDraw.get().run();
       ...
    }
};

Widget widget;
widget.registerCallback([](){ std::cout<<"drawing"; });
widget.draw();
```



Performance impact:  
* virtual call on copy/move/assigment, unless stored object is trivially copyable (memcpy/std::copy in this case). 
* virtual call on destruction, unless stored object is trivially destructible.