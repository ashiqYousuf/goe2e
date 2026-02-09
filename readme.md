# Critical Concepts


## Language Agnostic Concepts:


- File Descriptor: It’s just an integer (non-negative number) that the OS uses to identify an open file or I/O 
  resource viz socket, file, terminal or device etc.
    

- Stream:  A stream is like a channel or pipe through which data flows in or out of a program. A program has always
  3 pipes attached.
  - STDIN:   standard input stream, usually the keyboard.
  - STDOUT:  standard output stream, usually the console.
  - STDERR:  standard error stream, usually the console for error messages.


- Buffer: A buffer is a temporary storage area in memory where data is held before being processed.


- Buffer Overflow: Buffer overflow occurs when more data is written to a buffer than it can hold leading to program
  crashes or security vulnerabilities


- ASCII: maps 128 characters (English letters, digits, symbols) to numbers 0–127.
  Example: 'A' → 65, 'a' → 97.


- UNICODE: assigns a unique code point (number) to every character in every language, emoji, symbols, etc.
  Example: 'A' → U+0041, 'अ' → U+0905, '😊' → U+1F60A.


- UTF-8 encoding: A way to store Unicode code points in bytes.
  Variable length: Assigns 1–4 bytes per character.
  - ASCII characters → 1 byte.
  - Other characters → 2–4 bytes 
  - Example: strings in golang (physically) are utf-8 encoding of unicode characters (immutable sequence of characters).
    - byte: same as uint8
    - rune: same as int32


- There are many languages where everything is on the HEAP (interpreted languages). Allocating things on HEAP
  is inefficient (as you have to go through a pointer all the time) and there's more work for the garbage collector
  as well.



## Concurrency & Parallelism


- Concurrency: Dealing with multiple things at the same time.


- Parallelism: Actually doing multiple things at the same time. Its a subset of concurrency means it can not exist
  without concurrency.


- A CPU core can execute exactly ONE instruction at a time.

  - Single-Core CPU: 1 instruction at any instant.
  - Multi-Core CPU: N instructions at the same instant (1 per core).
  - Everything else (threads, goroutines) is illusion created by the OS + runtime.


- Process: Process is an:

  - An independent address space.
  - Has its own memory.
  - Has at least one thread.
  - Is scheduled by the OS (fork).
  - Creation cost is high.
  - Two processes are isolated by default, they can communicate via: sockets, files etc.


- Thread: Thread is a:

  - Unit of execution inside a process.
  - Shares (Threads share memory):
    - Heap
    - Globals
    - File descriptors
  - Weak isolation unlike processes.
  - Creation cost is low.
  - A process can have N threads.


- Context Switching: CPU stops running thread and starts another by saving/restoring:
  - Registers
  - Stack Pointer
  - Instruction Pointer
  - Might create performance issue.


- CPU Bound task:

  - Spends most time on CPU.
  - Example: Image Processing, Hashing etc.
  - Performance limited by CPU speed.


- IO Bound task:

  - Spends most time on I/O operation.
  - Example: HTTP Calls, file read/write, DB queries.
  - Performance limited by IO latency.

  
- Concurrency only helps IO Bound tasks not CPU bound [Single Core]. CPU is not busy during IO wait.

  - Example with single core:
    - Without concurrency:
      - Task A - HTTP Call -> 200 ms
      - Task B - HTTP Call -> 100 ms
      - Total = 300ms
    - With concurrency:
      - CPU schedules A
      - A waits
      - CPU schedules B
      - Both Wait Together
      - Total = MAX(200, 100) = 200ms approximately


- Does Concurrency help CPU bound tasks?

  - Single Core:
    - No.
    - Context Switching makes it worse.
  - Multi Core:
    - Yes.
    - Because tasks can truely run in parallel.



## Golang Closures [Only Go <1.22 version gotchas]:


- Closures: When a function inside another function "closes over" one or more local variables of the outer function. 
  The inner function gets a **reference to the outer function's vars**. Those variables many end up with a much longer
  lifetime than expected - as long as there's a ref to the inner function.

  ```go
    func fib() func() int {
      a, b := 0, 1
      return func() int {
        a, b = b, a+b
        return a
      }
    }
    
    f = fib() // gets own reference to a and b
    g = fib() // gets own reference to a and b
  ```


- Before Go 1.22, the loop variable in for range is REUSED for every iteration, meaning there is only ONE variable, not 
  a new one per iteration.


- Closures (goroutines, functions) capture the variable reference, not the value.
  ```go
  func closure() {
      a := 10
      f := func() {
          fmt.Println(a) // 20 output
      }
      a = 20
      f()
  }
  ```


- If single variable (LOOP variable) is shared across all closures, the closures will be reading the same end value if 
  executed asynchronously or at a later point of time.
  BUGGY CODE:
  ```go
  func main() {
      s := make([]func(), 3)
	  // same as: var i int (single i variable)
      for i := 0; i < 3; i++ {
		  // i := i CLOSURE CAPTURE POSSIBLE FIX
          s[i] = func() {
              fmt.Println(i)
          }
      }
  
	  // executing later: i has become 3 value now, so all closures having reference to i will read 3
      for i := 0; i < 3; i++ { // output: 3 3 3
          s[i]()
      }
  }
  ```

  ```go
  func main() {
      for i := 0; i < 3; i++ {
		  // i := i CLOSURE CAPTURE
          go func() {
			  // executed async later till i has become 3
              fmt.Println(i) // output: 3 3 3
          }()
      }
  
      time.Sleep(time.Millisecond * 100)
  }
  ```


- So never ever capture reference to LOOP variable (happens with closures).


- Another scenario is when we capture reference to loop variable (pointer capture)
  ```go
  func main() {
      s := make([]*int, 0)
  
      for i := 0; i < 3; i++ {
          s = append(s, &i) // never ever capture reference to loop variable
      }
  
      for _, v := range s {
          fmt.Println(*v) // Output: 3 3 3
      }
  }
  ```


- Why Go originally behaved like this - Performance + simplicity, but it backfired.
  Golden rule: Never store &loopVariable!


- Note below are SAFE operations:
  ```go
  func main() {
  
      type User struct {
          Name string
          Age  int
      }
  
      users := []User{
          {Name: "Ash", Age: 10},
          {Name: "Brock", Age: 15},
          {Name: "Misty", Age: 12},
      }
  
      tusers := make([]User, 0)
  
      for _, u := range users {
          tusers = append(tusers, u)
      }
  
      for _, u := range tusers {
          fmt.Println(u)
      }
  }
  ```
  

  ```go
  func main() {
  
      type User struct {
          Name string
          Age  int
      }
  
      users := []*User{
          &User{"John", 25}, // ADDR1
          &User{"Jane", 24}, // ADDR2
          &User{"Jack", 23}, // ADDR3
      }
  
	  // The code is equivalent to following:
      // sl := []*user{}
      // u := users[0] which contains ADDR1
      // s1 = append(s1, ADDR1)
      
      // u = users[1] which contains ADDR2
      // s1 = append(s1, ADDR2)
      
      // u = users[2] which contains ADDR3
      // s1 = append(s1, ADDR3)
  
      // s1 = [ADDR1, ADDR2, ADDR3]
  
      tusers := make([]*User, 0)
      for _, u := range users {
          tusers = append(tusers, u)
      }
  
      for _, u := range tusers {
          fmt.Println(u)
      }
  }
  ```


## Golang Specific Concepts (Gotchas):


- You cannot take the address of a map value because maps internally move/rearrange entries during resize, so the 
  address wouldn’t stay stable. Hence, we usually store pointers to structs in maps instead of structs directly.
  ```go
  func main() {
	type User struct{
		Name string
	}
	m := map[string]User{
		"1": User{"Bob"},
		"2": User{"Sally"},
	}

	u1 := &m["People"] // COMPILE ERROR
	fmt.Println(u1)
  }
  ```


- You can do the same with slices, but it's a bad idea (stale pointer risk when backing array reallocates).


- If you use : operator, then capacity of new slice = capacity of underlying array.
  ```go
  func main() {
      // &a: address of slice struct
      // %p, a: real address of underlying array
      a := []int{1, 2, 3}
      b := a[:1]
      c := b[:2]
  
      // a, b, c, d share same array
      fmt.Printf("%#v, %d %d %p\n", a, len(a), cap(a), a)
      fmt.Printf("%#v, %d %d %p\n", b, len(b), cap(b), b)
      fmt.Printf("%#v, %d %d %p\n", c, len(c), cap(c), c)
  
      d := a[0:1:1] // [i:j:k] j-i = len and k-i = cap
      fmt.Printf("%#v, %d %d %p\n", d, len(d), cap(d), d)
  
      d = append(d, -1) // new array allocated doesn't impact a
      fmt.Printf("%#v, %d %d %p\n", d, len(d), cap(d), d)
  
      // changing a via c
      c = append(c, 5)
      fmt.Println("_______________________________________")
      fmt.Printf("%#v, %d %d %p\n", a, len(a), cap(a), a)
      fmt.Printf("%#v, %d %d %p\n", b, len(b), cap(b), b)
      fmt.Printf("%#v, %d %d %p\n", c, len(c), cap(c), c)
      fmt.Printf("%#v, %d %d %p\n", d, len(d), cap(d), d)
  }
  ```
  
