# Thread-safe guard

## Introduction

Heap manager requires a special guard object to protect the heap when using in multiple thread/task/process programs. The type of the guard object must be defined in the user project (see below). Heap manager requires user-defined class-object of arbitrary type that has a pair of function-members `lock()/unlock()`. Typically, with using of RTOS, a mutual exclusion semaphore (mutex) is the most suitable feature to serve as thread-safe guard.

## Implementation

### General

Technically, the guard configuration is carried out by C++ template instantiation. Heap manager implemented as C++ template with template parameter `guard`:

```C++
namespace heap 
{

template <typename guard>
class manager 
{
...
private:
...
    guard Guard;           // thread-safe support 
...
```

Before including heap manager in the application program the user has to implement guard type as user-defined class/struct. The only requirement is the guard type must have two function-members to lock and unlock access to heap manager internals. 

### Single-thread guard

The simplest guard type is C++ struct that has two empty function-members:

```C++
struct heap_guard_default
{
    void lock()   { }
    void unlock() { }
};
```
This guard does nothing and is suitable for single-thread programs. 

### RTOS guard

There is more complex guard type required with using of RTOS. Usually, the most appropriate RTOS service for this goal is mutual exclusion semaphore - mutex. Lets some RTOS has mutex containing functions `mutex_acquire` and `mutex_release` to lock simultaneous access to some resource. Therefore, the guard type implementation can be the following:

```C++
#include <rtos_header_file.h>

struct heap_guard_rtos
{
    <RTOS mutex stuff declaration>;

    void lock()   { mutex_acquire(); }
    void unlock() { mutex_release(); }
};
```

### Heap configuration file

Heap configuration file is required to supply heap manager with heap guard type definition. The file has predefined name (`heapcfg.h`) because configuration file is included in `heap.h`. Typically, the file contains guard type definition[s] and `heap_guard` alias:

```C++
#ifndef HEAP_CONFIG_H
#define HEAP_CONFIG_H

struct heap_guard_default {...};
struct heap_guard_rtos {...};
...
//typedef heap_guard_default heap_guard;
typedef heap_guard_rtos heap_guard;

#endif // HEAP_CONFIG_H
```

Alias `heap_guard` required because this is predefined template parameter name.

### scmRTOS configuration

[scmRTOS][1] offers `OS::TMutex` interprocess communication service (IPCS) that has `lock()`/`unlock()` function-member pair itself, therefore, there is no need in additional guard type definition. Heap configuration file in case of `scmRTOS` looks like:

```C++
#ifndef HEAP_CONFIG_H
#define HEAP_CONFIG_H

#include <scmRTOS.h>

typedef OS::TMutex  heap_guard;

#endif // HEAP_CONFIG_H
```
[1]: https://github.com/scmrtos/scmrtos
