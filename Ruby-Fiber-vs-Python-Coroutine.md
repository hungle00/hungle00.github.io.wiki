## **C++ Standards Paper Insights**
http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n4024.pdf

Based on the C++ standards paper (N4024), here are key insights about fibers and coroutines:

### Fiber
- Fiber can be seen as 'user-space thread', it can have a lifespan independent of the code that launched it.
- When a Fiber blocks, it will yield control to a fiber scheduler to dispatch some other ready-to-run fiber.
- cooperative context switching

### Coroutine
- A coroutine is just a function that can suspend and resume, it does not have a conceptual lifespan independent of its invoker.
- Coroutine passes control to its caller immediately, and the invoker resumes a coroutine, without schedulers. 
- Coroutines can be chained: a source coroutine can feed values through one or more filter coroutines before those
values are ultimately delivered to consumer code.

## Sample
### Ruby
```rb
require 'async'

Async do  # This is the scheduler
  fiber1 = Fiber.new { puts "Fiber 1"; Fiber.yield; puts "Fiber 1 continued" }
  fiber2 = Fiber.new { puts "Fiber 2"; Fiber.yield; puts "Fiber 2 continued" }
  
  # Scheduler manages fiber execution
  fiber1.resume
  fiber2.resume
  fiber1.resume
  fiber2.resume
end
```
### Python
```python
import asyncio

async def coroutine1():
    print("Coroutine 1")
    await asyncio.sleep(0)  # Yield control
    print("Coroutine 1 continued")

async def coroutine2():
    print("Coroutine 2")
    await asyncio.sleep(0)  # Yield control
    print("Coroutine 2 continued")

# No explicit scheduler needed
asyncio.run(asyncio.gather(coroutine1(), coroutine2()))
```

 The corresponding operations are:  
   • a coroutine yields;  
   • a fiber blocks.   

When a coroutine yields, it passes control directly to its caller (or, in the case of symmetric coroutines, a designated
other coroutine).  
When a fiber blocks, it implicitly passes control to the fiber scheduler. Coroutines have no scheduler because they
need no scheduler.  