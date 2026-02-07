# Golang E2E


### Important points:

    1. File Descriptor: It’s just an integer (non-negative number) that the OS uses to identify an open file or I/O resource viz socket, file, terminal or device etc.

    2. Stream:  A stream is like a channel or pipe through which data flows in or out of a program. A program has always 3 pipes attached:

        1. STDIN:   standard input stream, usually the keyboard.
        2. STDOUT:  standard output stream, usually the console.
        3. STDERR:  standard error stream, usually the console for error messages.

    3. Buffer: a buffer is a temporary storage area in memory where data is held before being processed.

    4. Buffer Overflow: buffer overflow occurs when more data is written to a buffer than it can hold leading to program crashes or security vulnerabilities.

    5. ASCII: maps 128 characters (English letters, digits, symbols) to numbers 0–127. 
    Example: 'A' → 65, 'a' → 97.

    6. Unicode: assigns a unique code point (number) to every character in every language, emoji, symbols, etc. 
    Example: 'A' → U+0041, 'अ' → U+0905, '😊' → U+1F60A.

    7. UTF-8 encoding: A way to store Unicode code points in bytes.
    Variable length: 1–4 bytes per character.
    ASCII characters → 1 byte
    Other characters → 2–4 bytes

    8. Strings in go (physically) are utf-8 encoding of unicode characters (immutable sequence of characters).
        a. byte: same as uint8
        b. rune: same as int32

    9. There are many languages where everything is on the heap (interpreted languages). Allocating things on heap 
    is inefficient (you have to go through a pointer all the time) and there's more work for the garbage collector.

    10. Closures: When a function inside another function "closes over" one or more local variables of the outer
    function. The inner function gets a reference to the outer function's vars. Those variables many end up with a
    much longer lifetime than expected - as long as there's a ref to the inner function.
    Example:

```go
    func fib() func() int {
        a, b := 0, 1
        return func() int {
            a, b = b, a + b
            return a
        }
    }
```

    11. 


### Golang specific:

    1. You can not take address of a map entry. Because maps internally rearrange whenever we do inserts etc. Same is the
    case with slices (Stale Pointer). So you always have map values as struct pointers.




