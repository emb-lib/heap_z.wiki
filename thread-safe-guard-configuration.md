# Thread-safe guard

## Introduction

Heap manager requires a special guard object to project heap management when using in multiple thread/task/process programs. The type of the guard object must be defined in the user project. Heap manager allows to use user-defined class-object of arbitrary type that has a pair of function-members `lock()/unlock()`. Typically, with using of RTOS, a mutual exclusion semaphore (mutex) is the most suitable feature to serve as thread-safe guard.

## Implementation

Technically, the guard configuration is carried out on base of C++ template instantiation. Heap manager implemented as C++ template with template parameter `heap_guard`:

```C++
template <typename guard>
class heap 
{
...
private:
...
    guard Mutex;           // thread-safe support 
...
```

Before including heap manager in the application program the user has to implement guard type as user-defined class/struct. The only requirement is the guard type must have two function-members to lock and unlock access to heap manager internals. 

The simplest guard type is C++ struct that has two empty function-members:

```C++
struct heap_guard_default
{
    void lock()   { }
    void unlock() { }
};
```
This guard does nothing and is suitable for single-thread programs. 
