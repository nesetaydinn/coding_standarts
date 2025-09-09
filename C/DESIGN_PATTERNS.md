# Common Design Patterns In Embedded C

Firstly, we will talk about important the design patterns.

## Object Pattern (My best creational Pattern 😎👌🔥)

The object pattern organizes data into hierarchical structures and uses functions designed to operate specifically on that data. Its core principle is that data is passed through the code rather than accessed from an external source. This significantly improves architectural clarity by making it explicitly clear what data a function will use or modify.

- `Data is accessed via self`: An object's data is only accessed through its own methods, using the self (or mobj or obj) parameter.

- `No global data access`: Global or singleton data is never accessed directly but is instead provided through controlled methods, promoting loose coupling.

- `No static data in functions`: All data an operation needs is stored within the object instance itself; methods do not rely on static variables.

- `Data flows with the call path`: Data is explicitly passed between methods, creating clear boundaries. This clarity is especially beneficial for multithreading, as it simplifies identifying which data needs to be locked for safe concurrent access.

### Advantages

This programming approach offers several key advantages:

- `Clear Scope`: It provides precise control over data access, significantly reducing the risk of accidental data changes.

- `Reentrancy`: Functions are inherently reentrant and thread-safe because they avoid any global or static state.

- `Easy Locking`: It simplifies multi-threaded code by making it obvious which data needs to be locked for concurrent access.

- `Simplified Testing`: Code is easy to test in isolation by injecting mock objects instead of relying on complex global state.

- `Clear Data Flow`: The explicit passing of data through parameters makes the program's logic easy to follow, debug, and understand just by reading the code.

### Implementation

> Header file of object
```C
//....

typedef struct
{
  uint32_t flags;
  // ...
} my_obj_status_t;


typedef struct
{
  my_obj_status_t status;
  // ...
} my_obj_t;

//....

bool my_obj_Init(my_obj_t *self);

bool my_obj_DeInit(my_obj_t *self);

```
> Source file
```C

bool my_obj_Init(my_obj_t *self)
{
  if (NULL == self)
    return false;
  memset(self, 0, sizeof(*self));

  // ...

  return true;
}

bool my_obj_DeInit(my_obj_t *self)
{
  // Cleanup
}

```

In the object pattern, the user (or calling code) is responsible for managing the memory allocation of objects. This means the user must explicitly create the object, either by:

- Allocating it on the stack (common in languages like C++ for local, short-lived objects), or
- Embedding it as a member inside another object (which then manages its lifetime).

This approach contrasts with patterns where objects might manage their own allocation internally or be obtained from a global pool. It emphasizes explicit ownership and control.

> How to use
```C
#include "my_obj.h"

typedef struct
{
  my_obj_t obj;
} sys_manager_t;

bool sys_manager_Init(sys_manager_t *self)
{
  if (NULL == self)
      return false;
  memset(self, 0, sizeof(*self));

  // ...

  return my_obj_Init(&self->obj);
}

```

The system manager or the application starts the `my_obj`. Implementation Rules:

- `Functions Act on Objects`: Every function must operate on a primary object, passed as a self argument. This object is the main focus of the function's operation and where results are stored. Other parameters only modify how the function acts on self. Data returned directly to the caller is considered "exported," transferring its responsibility to them.

- `Clear Naming and Organization`: Functions must be prefixed with their object's type name (e.g., list_add()) and be located in a file named after the object. This ensures immediate clarity and organization.

### Key Best Practices
- `Avoid Static Variables`: Completely avoid static variables inside functions. They violate the pattern's core principle by creating hidden, global state that isn't passed through the self pointer, breaking reentrancy and data flow clarity.

- `Consistently Use self`: Always name the primary object pointer parameter self. This establishes a standard, removes ambiguity, and is compatible across languages (C, C++, Python, Rust). Avoid alternatives like me, dev, or obj.

- `Enforce Consistent Naming`:
    - The main struct, its header file, and its source file should share the same name (e.g., struct my_object in my_object.h and my_object.c).

    - All functions that operate on the object must use the object's name as a prefix (e.g., my_object_init(), my_object_do_something()).

- `Standardize Initialization and Cleanup`:
    - Provide mandatory _Init and _DeInit functions (e.g., my_object_Init, my_object_DeInit).
    - The _init function must always, at a minimum, set the entire object's memory to zero. This is critical for stack-allocated objects to ensure a predictable initial state and prevent bugs from uninitialized variables. The user is responsible for calling these functions.

## Mutual Exclusion Pattern

The mutex is a synchronization primitive designed for mutual exclusion between threads. Its key characteristics are:

- `Thread-Specific`: Unlike semaphores or spinlocks, a mutex cannot be used within interrupt handlers. It must be locked and unlocked by the same application-level thread.

- `Priority Inheritance`: A core feature of this mutex implementation is its handling of priority inversion. It employs a mechanism (like priority inheritance) to temporarily raise the priority of a low-priority thread that holds a lock needed by a high-priority thread, thus avoiding blocking and ensuring predictable scheduling.

- `Implementation Focus`: The discussion will cover both how the mutex is implemented and how it operates to manage thread access to shared resources.

### Advantages

Compared to lower-level primitives like semaphores, a mutex provides two key advantages:

- `Priority Inversion Avoidance`: A mutex implements priority inheritance. This mechanism prevents a high-priority thread from being blocked indefinitely by a low-priority thread that holds a needed lock. It temporarily raises the priority of the low-priority thread until it releases the mutex, ensuring the high-priority thread can proceed as soon as possible.

- `Ease of Use and Debugging`: Mutexes are designed for simplicity and safety in mutual exclusion scenarios. They often include ownership checks, ensuring that the same thread that locked the mutex must be the one to unlock it. This provides a valuable layer of debugging and prevents common programming errors.

### Implementation

When code is split into threads (running in parallel on multiple cores or contending on a single core), we need mutually exclusive access to shared data.

- `The Problem with Spinlocks`: While a spinlock provides safety, it is inefficient for general use. It lacks thread awareness, blocks thread switching and interrupts, and is only suitable for very short, low-level critical sections.

- `The Need for a Thread-Aware Solution`: A broader solution is needed—a locking mechanism that is aware of thread scheduling and does not require long-term interrupt blocking.

- `The Solution`: The mutex is designed to solve this exact problem. It provides mutual exclusion in a thread-aware manner, allowing for efficient locking over longer periods without disrupting the entire system's responsiveness.

> Header file
```C
#include <FreeRTOS.h>
#include <task.h>
#include <semphr.h>

//....

typedef struct
{
  uint32_t flags;
  // ...
} my_obj_status_t;


typedef struct
{
  SemaphoreHandle_t mutex;
  my_obj_status_t status;
  // ...
} my_obj_t;

//....

bool my_obj_Init(my_obj_t *self);

bool my_obj_SetFlag(my_obj_t *self, uint32_t flags);

bool my_obj_DeInit(my_obj_t *self);

```
> Source file
```C

bool my_obj_Init(my_obj_t *self)
{
  if (NULL == self)
    return false;
  memset(self, 0, sizeof(*self));

  // ...

  self->mutex = xSemaphoreCreateMutex();
  if (NULL == self->mutex)
    return false;
  return true;
}

bool my_obj_SetFlag(my_obj_t *self, uint32_t flags)
{
  if (xSemaphoreTake(self->mutex, portMAX_DELAY) != pdTRUE)
    return false;

  self->status.flags = flags;
  xSemaphoreGive(self->mutex);
  return true;
}

bool my_obj_DeInit(my_obj_t *self)
{
  // Cleanup
}

```

### Key Best Practices

- `Object-Oriented Design`: The most effective way to manage concurrency is to encapsulate each shared resource and its mutex within a well-defined object. This makes it clear and enforceable that all access to the resource's data must be done through its public API, which internally acquires the mutex. This prevents messy, ad-hoc locking strategies.

- `Lock Data, Not Code`: The most effective way to manage concurrency is to encapsulate each shared resource and its mutex within a well-defined object. This makes it clear and enforceable that all access to the resource's data must be done through its public API, which internally acquires the mutex. This prevents messy, ad-hoc locking strategies.

- `Reschedule in Work Queues`: When using a mutex within a work queue item, you should avoid blocking. Instead, try to acquire the mutex with a zero timeout. If it's busy, reschedule the work item to run again later rather than waiting. This prevents a single locked mutex from blocking the entire work queue and maintains system responsiveness.

## Semaphore Pattern

The semaphore pattern is a synchronization primitive built on top of spinlocks. Its key purpose is fundamentally different from mutual exclusion:

- `Primary Purpose`: Signaling. Unlike a mutex or spinlock, a semaphore is primarily designed for signaling and coordination between multiple application-level threads, or between threads and interrupt handlers. It manages workflow, not just data access.

- `Mechanism`: It operates by allowing threads to "take" or "give" (wait/post) a semaphore. When a thread "takes" a semaphore that is not available, it is put to sleep, allowing the CPU to execute other tasks. This is a more efficient wait than a spinlock's busy-looping.

- `Control Flow`: Its core function is to control the execution flow of the system. By "giving" a semaphore, one part of the code (e.g., an interrupt) can signal another part (e.g., a waiting thread) that a specific event has occurred or a resource is available, deciding "where the CPU is going to jump next."

### Advantages

- `Lightweight Signaling`: Semaphores are a very lightweight synchronization primitive. Their core function is simple: to put a thread to sleep ("pend") until the semaphore is available and then efficiently wake up the highest priority waiting thread when it is.

- `Interrupt Handler Usability`: A major advantage is that semaphores can be used from interrupt handlers. This makes them the simplest and most efficient mechanism for an interrupt to signal an application thread that an event has occurred or data is ready. This is a key difference from mutexes, which cannot be used in interrupts.

- `Superior for Interrupts`: Compared to other methods like work queues, using a semaphore from an interrupt is less memory intensive and often simpler, as it directly wakes up the existing thread that is waiting for the signal.

### Implementation

The semaphore implementation in FreeRTOS is built on top of its queue mechanism. In essence, semaphores are data-less queues.

The Basic Principle:
When you call xSemaphoreCreateBinary(), it internally creates a queue with a length of 1.

Take Operation:

- `xSemaphoreTake()` internally calls `xQueueReceive()`.

- If the queue is empty (semaphore count is 0), the task is moved to the blocked list.

- The scheduler immediately switches to another task, freeing the CPU.

Give Operation:

- `xSemaphoreGive()` internally calls xQueueSend().

- If the queue is already full (semaphore count is 1), it returns an error.

- The highest priority task from the blocked list is moved to the ready list.

Give from ISR:

- `xSemaphoreGiveFromISR()` directly triggers the scheduler.

- A PendSV interrupt is fired to perform a context switch.

- Atomic operation is guaranteed by using spinlocks or critical sections.

Critical Implementation Details:

- All operations are performed inside a critical section to ensure thread-safety.

- The semaphore count value is actually stored as the queue's item count.

- Blocked tasks are sorted in a priority queue for efficient scheduling.

In a nutshell: FreeRTOS semaphores are a lightweight abstraction layer that wraps the queue mechanism. They leverage the existing, robust queue functionality to provide synchronization without actually transporting any data, making them extremely efficient for task signaling and mutual exclusion.

> Header file
```C

#include <FreeRTOS.h>
#include <task.h>
#include <semphr.h>

#define MY_OBJ_SENDING_TIMEOUT 5 // mSec

//....

typedef struct
{
  uint32_t flags;
  // ...
} my_obj_status_t;


typedef struct
{
  <peripheral_handler> hperip;
  SemaphoreHandle_t tx_semaphore;
  my_obj_status_t status;
  // ...
} my_obj_t;

//....

bool my_obj_Init(my_obj_t *self);

bool my_obj_SendPacksOnDMA(my_obj_t *self, ...);

bool my_obj_TxIRQHandler(my_obj_t *self, <peripheral_handler>* hperip);

bool my_obj_DeInit(my_obj_t *self);

```
> Source file
```C

bool my_obj_Init(my_obj_t *self)
{
  if (NULL == self)
    return false;
  memset(self, 0, sizeof(*self));

  // ...

  self->tx_semaphore = xSemaphoreCreateBinary();
  if (NULL == self->tx_semaphore)
    return false;
  return true;
}

bool my_obj_SendPacksOnDMA(my_obj_t *self, ...)
{
  // ...
  send_method_by_HAL_API();

  if (xSemaphoreTake(self->tx_semaphore, pdMS_TO_TICKS(MY_OBJ_SENDING_TIMEOUT)) != pdTRUE)
      return false;
  return true;
}

bool my_obj_TxIRQHandler(my_obj_t *self, <peripheral_handler>* hperip)
{
  if (hperip->Instance != self->hperip->Instance)
      return;

  BaseType_t _higher_pri_task_woken = pdFALSE;
  xSemaphoreGiveFromISR(self->tx_semaphore, &_higher_pri_task_woken);
  portYIELD_FROM_ISR(_higher_pri_task_woken);
}

bool my_obj_DeInit(my_obj_t *self)
{
  // Cleanup
}

```

Go to [Naming conventions part](NAMING_CONVENTION_RULES.md)
