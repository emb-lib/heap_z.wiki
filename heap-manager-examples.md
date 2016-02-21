# Some usage examples

## Memory pool declaration
At first, memory pool must be declared, for example:

```C
#include <stdint.h>

uint32_t HeapPool[4096/sizeof(uint32_t)];
```

Heap pool may have any language-supported name.

Another example - placing heap pool in separate memory section:

```C
__attribute__((section(".heap")))
uint32_t HeapPool[ 4096/sizeof(uint32_t) ];
```

## Heap configuration file

Heap configuration file `heapcfg.h` must be created and added to the user project. See [thread-safe guard page](https://github.com/emb-lib/heap_z/wiki/thread-safe-guard-configuration) for more details.

## Heap object declaration

```C++
heap<heap_guard> Heap(HeapPool, sizeof(HeapPool));
```
Or if memory pool object declared in the same scope (i.e. type and size of the object are known), there is more short alternative:
```C++
heap<heap_guard> Heap(HeapPool);
```

Note, that object name `Heap` and template parameter name `heap_guard` are predefined and cannot be changed by user.  

<hr>
<a name="footnote1"></a>[1] Memory pool can be placed anywhere in memory, not in separate section only.

