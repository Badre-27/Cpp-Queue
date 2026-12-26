# C++ Queue

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)

A fixed-capacity, generic FIFO (First-In, First-Out) queue implemented with a circular array in C++17.

This repository demonstrates queue fundamentals: wrapping indices, constant-time operations, capacity tracking, and overflow/underflow handling. It also includes an example that processes a list of tasks in arrival order.

## Features

- Generic `Queue<T, Capacity>` template
- Circular-array indexing for efficient reuse of storage
- `enqueue` and `dequeue` in constant time
- Front and back access
- Overflow and underflow error handling
- Supports user-defined types such as `Task`

## Quick Start

### Linux and macOS

```bash
chmod +x run.sh
./run.sh
```

### Windows

```cmd
build.bat
```

The build scripts compile `main.cpp` with C++17 and run the resulting executable.

## Requirements

- A C++17 compiler
- `g++` or `clang++` in `PATH`

Install a compiler:

| Platform | Command or installer |
| --- | --- |
| Ubuntu/Debian | `sudo apt install build-essential` |
| macOS | `xcode-select --install` |
| Windows | [MSYS2](https://www.msys2.org/) or [Visual Studio](https://visualstudio.microsoft.com/) |

## Manual Build

### Linux/macOS

```bash
g++ -std=c++17 -Wall -o queue main.cpp
./queue
```

### Windows (MinGW-w64)

```cmd
g++ -std=c++17 -Wall -o queue.exe main.cpp
queue.exe
```

## API

`Queue<T, Capacity>` accepts a value type and a compile-time maximum capacity:

```cpp
Queue<int, 5> numbers;
```

| Method | Description |
| --- | --- |
| `enqueue(const T&)` | Adds a value to the back; throws `std::overflow_error` if full |
| `T dequeue()` | Removes and returns the front value; throws `std::underflow_error` if empty |
| `front()` | Returns a reference to the front value |
| `back()` | Returns a reference to the back value |
| `size()` | Returns the number of stored values |
| `capacity()` | Returns the compile-time queue capacity |
| `empty()` | Returns whether the queue contains no values |
| `full()` | Returns whether the queue is at capacity |
| `clear()` | Removes all values |

## Example

```cpp
Queue<int, 3> queue;

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);

while (!queue.empty()) {
    std::cout << queue.dequeue() << '\n';
}
```

The sample in `main.cpp` also demonstrates:

- Reusing array space after a circular wrap
- Processing `Task` objects in FIFO order
- Handling overflow and underflow exceptions

## Complexity

| Operation | Time complexity | Space complexity |
| --- | --- | --- |
| `enqueue` | O(1) | O(1) |
| `dequeue` | O(1) | O(1) |
| `front` / `back` | O(1) | O(1) |
| `size` / `empty` / `full` | O(1) | O(1) |
| Storage | - | O(Capacity) |

## Project Files

| File | Purpose |
| --- | --- |
| `main.cpp` | Queue implementation and runnable demonstrations |
| `run.sh` | Build and run script for Linux/macOS |
| `build.bat` | Build and run script for Windows |
| `.gitignore` | Ignored build products and editor files |

## Contributing

Contributions are welcome. For changes or bug reports, open an issue or submit a pull request.

## Support

For help, open a GitHub issue and include:

- Your operating system and compiler
- The command you ran
- The complete error output
- A minimal description of what you expected
