# Thread-safe guard

## Introduction

Heap manager requires a special guard object to project heap management when using in multiple thread/task/process programs. The type of the guard object must be defined in the user project. Heap manager allows to use user-defined class-object of arbitrary type that has a pair of function-members `lock()/unlock()`. Typically, with using of RTOS, a mutual exclusion semaphore (mutex) is the most suitable feature to serve as thread-safe guard.

## Implementation