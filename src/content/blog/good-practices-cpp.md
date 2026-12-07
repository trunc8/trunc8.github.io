---
title: "Efficient C++"
pubDate: 2024-02-10
description: "Recitation material on efficient C++ covering data structures, debugging, profiling, and modern C++ features"
theme: "Programming & Systems"
tags: []
mathjax: false
draft: false
---

<iframe width="600" height="350"
src="https://www.youtube.com/embed/37RpDsCqOYA?rel=0&amp;controls=1&amp;start=0"
frameborder="0"
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
allowfullscreen></iframe>
<br />
<br />

#### Table of Contents
1. [Introduction](#introduction)
1. [Data Structures](#data-structures)
1. [Principles while Choosing Data Structure](#principles-while-choosing-data-structure)
1. [How to Optimize Code?](#how-to-optimize-code)
1. [What is Debugging and Profiling?](#what-is-debugging-and-profiling)
1. [Debugging Across Multiple C++ Files](#debugging-across-multiple-c-files)
1. [Debugging Demos](#debugging-demos)
1. [Profiling Methods](#profiling-methods)
1. [Features of C++](#features-of-c)
1. [Repository of C++ code for Common Tasks](#repository-of-c-code-for-common-tasks)
1. [Gotcha Moments for me](#gotcha-moments-for-me)
1. [Appendix](#appendix)
1. [References](#references)


### Introduction
This blog contains material that I prepared for my recitation "Efficient C++." I presented this on Feb 12, 2024 to the *Planning Techniques for Robotics* class at CMU.

### Data Structures
An Abstract Data Type is an interface for interacting with data. It defines operations and results, but not how they're implemented. Examples:

- Priority Queue
- List
- Set
- Stack
- Queue
- Map
- Tree
- Graph

Data Structure is an implementation of an Abstract Data Type. For example, a priority queue is usually implemented as a binary heap, and a list as an array or a linked list. Data structures you should know for robot planning:

- unordered_map and unordered_set: average O(1) lookup, insertion and deletion (hash table)
- map and set: keys always sorted and unique, O(log n) operations (balanced binary search tree)
- priority_queue: a binary heap. It is a **max** heap by default. For a min heap (e.g. the open list in A* or Dijkstra), use `std::priority_queue<T, std::vector<T>, std::greater<T>>`
- stack and queue
- list
- Graph: Adjacency Matrix, Adjacency List, (Vertices, Edges)
- Tree: struct Node


### Principles while Choosing Data Structure
1. Data Access Patterns: For fast access by index, use arrays/vectors. For fast access by key, use hash tables. For sequential traversal, arrays/vectors are usually fastest because their elements are contiguous in memory (cache friendly).
2. Data Relationship: Use trees for hierarchical data, graphs for interconnected data. For example, trees are ideal for family trees, while graphs suit social networks.
3. Frequency of Operations: If your application involves frequent insertions and deletions in the middle of a sequence, linked lists (O(1) at a known position) or balanced trees (O(log n)) can be more efficient than arrays (O(n) shifting).
4. Memory Efficiency: Consider the memory overhead of each data structure. For instance, linked lists consume more memory than arrays due to storage of additional pointers.

Specific to robot planning problems:

- Breadth-first-search uses the Queue data structure
- Depth-first-search uses the Stack data structure. It can also be implemented using recursion. DFS still uses the same data structure because recursion follows the call stack.


### How to Optimize Code?
- Strength reduction: Replace an expensive operation with a cheaper equivalent, e.g. replace `i * stride` inside a loop with a running addition, or `x / 2` with `x >> 1` for unsigned integers. Compilers do much of this automatically with `-O2`
- Closed forms: Replace a loop that sums the first N integers with N(N+1)/2
- Check if there are more efficient data structures based on the most frequent operation on the data structure (like lookup table)
- Use Algorithms with faster time complexity (Big O)


### What is Debugging and Profiling?
#### Debugging
Debugging means to look for bugs and their cause in applications. A bug can be an error or just some unexpected behaviour (e.g. a user complains that they receive an error when they use an invalid date format). The problem is that the error may occur several lines of code after the actual bug. Therefore, we need principles of debugging to quickly locate the bug. Typically a debugger is used that can pause the execution of an application, examine variables and manipulate them.

#### Profiling
Profiling typically refers to CPU Profiling. It's a method to detect how long each function or each line of code takes to run and how often it gets executed. The profiler is used to find the bottlenecks in the code. Once you detect it, you might greatly increase the speed of execution by applying efficient C++ principles to the bottleneck.


### Debugging Across Multiple C++ Files
#### Without tools
This is the simplest form of debugging. Make expectations on what the variable values should be for a certain input. Print variables at various steps to check that it matches expectation.

Something I use a lot is the pincer move. If my function containing the bug is a large block of code, I will put print statements at the beginning and end. Let's say, the former print statement is alright but the latter print statement shows that something went wrong. Like a pincer, I keep moving my print statements inwards from the front and the back. It converges to the line(s) that are actually causing the bug. This principle becomes more useful with larger code spanning multiple files. I quickly reduce my search space by converging like this.

#### With Tools (Terminal)
Check the [Debugging Demos](#debugging-demos) section to see an example of using these.
```sh
g++ -g hello_world.cpp helper.cpp
# -g flag produces debugging information in the operating
# system's native format that gdb can use
gdb -tui ./a.out
# -tui flag opens the terminal user interface
```

#### With Tools (VSCode)
Check the [Debugging Demos](#debugging-demos) section to see an example of using these.

Steps:

- Create a `.vscode` folder in your project folder
- Create and add the below two `json` files to the `.vscode` folder
- Open the `.cpp` file containing the `int main()` function
- Click on `Run and Debug` or press `Ctrl+Shift+D`
- Select the `(gdb) Launch` configuration from the list
- The debugger should begin working
- If your executable takes input arguments, add them as comma-separated strings to the `"args": []` field in `launch.json` and run the debugger again

`tasks.json`
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "shell",
            "label": "C/C++: g++ build active file",
            "command": "/usr/bin/g++",
            "args": [
                "-g",
                "${fileDirname}/*.cpp",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}"
            ],
            "options": {
                "cwd": "/usr/bin"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

`launch.json`
```json
{
    "configurations": [
    {
        "name": "(gdb) Launch",
        "type": "cppdbg",
        "request": "launch",
        "program": "${fileDirname}/${fileBasenameNoExtension}",
        "preLaunchTask": "C/C++: g++ build active file",
        "args": [], // Remember to add arguments needed by your program
        "stopAtEntry": false,
        "cwd": "${fileDirname}",
        "environment": [],
        "externalConsole": false,
        "MIMode": "gdb",
        "setupCommands": [
            {
                "description": "Enable pretty-printing for gdb",
                "text": "-enable-pretty-printing",
                "ignoreFailures": true
            },
            {
                "description": "Set Disassembly Flavor to Intel",
                "text": "-gdb-set disassembly-flavor intel",
                "ignoreFailures": true
            }
        ]
    }
    ]
}
```


### Debugging Demos
*If you want to follow along with these demos, please clone [this repository](https://github.com/trunc8/efficient-cpp)*
#### Terminal
<iframe width="600" height="350"
src="https://www.youtube.com/embed/5e0M7F8CB1U?rel=0&amp;controls=1&amp;start=0"
frameborder="0"
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
allowfullscreen></iframe>
[Guide on what those shortcuts mean](https://www.tutorialspoint.com/gnu_debugger/gdb_commands.htm)
<br>

#### VSCode
<iframe width="600" height="350"
src="https://www.youtube.com/embed/chUfsvwmjEI?rel=0&amp;controls=1&amp;start=0"
frameborder="0"
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
allowfullscreen></iframe>
<br>


### Profiling Methods
#### Without tools
This is the simplest form of profiling based on timing blocks of code. Print time taken between two points in the code using `chrono`

```cpp
#include <chrono> // At the top
#include <cstdio>

// steady_clock is monotonic, so it is the right clock for measuring intervals.
// high_resolution_clock may be an alias for system_clock, which can jump.
auto start = std::chrono::steady_clock::now();
/**
* Some computation
*/
auto end = std::chrono::steady_clock::now();
auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start).count();
printf("Wall clock time: %.2f s\n", duration / 1.0e6);
```

#### With tools
A sampling CPU profiler interrupts the program at a fixed rate (for example, every millisecond) and records which function is executing. Functions that show up in many samples are where the time goes.

Names of some tools:

- `perf` (Linux)
- Valgrind's `callgrind` (exact instruction counts, slower)
- `gprof` (compile with `-pg`)
- TAU - Tuning and Analysis Utilities

Steps: [1](https://stackoverflow.com/a/771005), [2](https://stackoverflow.com/questions/40323919/profile-c-program-in-perf)

### Features of C++
#### Assert
When to use?
- Universal truths
- For ensuring that assumptions which the code is based on are actually true in reality, before the code continues processing under those assumptions
- Indicate that you're breaking your own contract, your program invariants
- Example: a frequency computed from a stream of events must never be negative. If an assert fails, it is a bug in your program, not bad input
- `assert` is compiled out when `NDEBUG` is defined (typical release builds), so never put code with side effects inside an assert

#### Operator overloading
Check the example usage in my [Foreign Exchange Converter](https://github.com/trunc8/fx-converter-cpp) project. Relevant snippets from the project code:
```cpp
ostream &operator<<(ostream &os, const set<string> &s) {
  for (auto const &i: s) {
    os << i << " ";
  }
  os << "\n";
  return os;
}
```

#### Function Template
Check the example usage in my [Foreign Exchange Converter](https://github.com/trunc8/fx-converter-cpp) project. Relevant snippets from the project code:
```cpp
template<typename T>
void printSet(set<T> const &s) {
  // for(auto i : s) makes a copy of each element of s
  for (auto const &i: s) {
    cout << i << " ";
  }
  cout << endl;
}
```

#### Lambda and Capturing
Check the example usage in my [Foreign Exchange Converter](https://github.com/trunc8/fx-converter-cpp) project. Relevant snippets from the project code:
```cpp
int main(void) {
  ...

  // Using lambda expression
  auto validateCurrency = [valid_curr](string curr) -> bool {
    return valid_curr.find(curr) != valid_curr.end();
  };
  // [valid_curr] captures the set by value (a copy). [&valid_curr] would
  // capture it by reference and avoid the copy.

  if (!validateCurrency(curr1) || !validateCurrency(curr2)) {
    cout << "Please use valid currency code. Exiting.\n";
  }
  else {
    ...
  }
  ...
}
```

#### File IO
Check the example usage in my [Foreign Exchange Converter](https://github.com/trunc8/fx-converter-cpp) project. We have `currency_codes.txt` as a text file in the same directory. Relevant snippets from the project code (the more common idiom is `while (getline(input, line))`, which stops as soon as a read fails):
```cpp
#include <fstream>

void fetchValidCurrency(set<string> &valid_curr) {
  if (ifstream input{"currency_codes.txt"}) {

    while (input) {
      string line;
      getline(input, line);

      if (line.empty())
        continue;

      valid_curr.insert(line);
    }
  }
}
```

#### Smart Pointers
```cpp
#include <iostream>
#include <memory>

/** WITHOUT UNIQUE POINTERS
 struct Node {
     int* arr;
     int* num;
     Node() {
         arr = new int[26];
         num = new int();
     }
     ~Node() {
         delete[] arr;
         delete num;
     }
 };
 */

// WITH UNIQUE POINTERS (std::make_unique needs C++14)
struct Node {
    std::unique_ptr<int[]> arr;
    std::unique_ptr<int> num;
    Node() {
        arr = std::make_unique<int[]>(26);
        num = std::make_unique<int>();
    }
};

std::unique_ptr<Node> returnNode(int num) {
    std::unique_ptr<Node> node_ptr = std::make_unique<Node>();
    *node_ptr->num = num;
    return node_ptr;
}

int main() {
    Node node1;
    node1.arr[3] = 5;
    for (int i = 0; i < 26; i++) {
        std::cout << node1.arr[i] << " ";
    }

    *node1.num = 2;
    std::cout << std::endl << *node1.num << std::endl;

    std::unique_ptr<Node> node2 = returnNode(5);
    for (int i = 0; i < 26; i++) {
        std::cout << node2->arr[i] << " ";
    }
    std::cout << std::endl << *node2->num << std::endl;

}
```


### Repository of C++ code for Common Tasks
Sort vector `nums` while keeping track of indices

```cpp
vector<pair<int,int>> vp(nums.size());
for(int i=0; i<nums.size(); i++){
    vp[i] = make_pair(nums[i],i);
}
sort(vp.begin(), vp.end()); // By default sorts using the first item
```

Convert a string `str` to upper case
```cpp
// Cast to unsigned char: passing a negative char to toupper is undefined behavior
std::transform(str.begin(), str.end(), str.begin(),
               [](unsigned char c) { return std::toupper(c); });
```

### Gotcha Moments for me
- Clarification about pointers
    - Pointers are also passed by value. A function receives a copy of the pointer, so it can modify the object pointed to, but reassigning the pointer itself is not visible to the caller unless you pass the pointer by reference (`ListNode*&`)
- `nullptr`, not `NULL`

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
public:
    ListNode* reverseList(ListNode* head) {

        ListNode* reverse_head = nullptr;
        ListNode* prev = nullptr;
        reverse(head, prev, reverse_head);
        return reverse_head;
    }


    // This will work-
    void reverse(ListNode* curr, ListNode* prev, ListNode* &reverse_head) {

    // This will not-
    // void reverse(ListNode* curr, ListNode* prev, ListNode* reverse_head) {
    // Because even a pointer reverse_head needs to be passed by reference

        if(curr == nullptr){
            reverse_head = prev;
            if(prev != nullptr){
                cout << prev->val << endl;
                cout << reverse_head->val << endl;
            }
            return;
        }
        reverse(curr->next, curr, reverse_head);
        if(reverse_head != nullptr)
            cout << reverse_head->val << endl;
        if(prev != nullptr)
            cout << prev->val << endl;
        curr->next = prev;
        return;
    }
};
```


### Appendix
#### FAQs
1. Why is it `std::string` but simply `int` or `float`?
    - The string data type is not built into the C++ language, but is implemented as part of the C++ standard library, in the std namespace. `std` is the namespace in which all of the C++ standard library functions, classes, and objects reside.

#### Memory Analysis & Debugging Tools
- GDB
- Valgrind
- Setting MALLOC_CHECK_=3 and MALLOC_PERTURB_ environment variables.
- Cppcheck for static code analysis. [List of checks](https://sourceforge.net/p/cppcheck/wiki/ListOfChecks/)
- [gperftools](https://github.com/gperftools/gperftools) (Google Performance Tools): tcmalloc, heap checker, heap profiler, CPU profiler
- [perf](https://lacasa.uah.edu/portal/Upload/tutorials/perf.tool/PerfTool.pdf)
    - `perf record -g ./my_program args` runs the program and writes samples to a `perf.data` file in the current directory
    - `perf report` reads `perf.data` and shows where time was spent
    - `perf top -p <pid>` attaches to an already running process without restarting it, and shows a live list of functions sorted by CPU time
    - Compile with `-g` so perf can show function names and source lines
- Objdump: objdump (part of the GNU Binutils) is a program for displaying various information about object files.
- `ps aux | grep <executable_name>` shows the memory and CPU usage of a running process.
- readelf: for example, to see which compiler flags a binary was built with:
    - `$ gcc -O2 -frecord-gcc-switches a.c`
    - `$ readelf -p .GCC.command.line a.out`

Debugging:

- General purpose debuggers: GDB, RR
- Memory error detectors: valgrind's memcheck, AddressSanitizers
- Thread error detectors: ThreadSanitizer
- Tracing: strace (system calls), ltrace (library calls). `ldd` lists the shared libraries a binary depends on
- OpenGL: apitrace

Profiling:

- CPU: valgrind's callgrind, Linux perf, Intel VTune Profiler
- Heap memory: valgrind's massif, heaptrack
- OpenGL: apitrace
- System-wide: LTTng

Testing:

- Static code analysis: clang analyzer, Coverity
- Code coverage: gcov


### References
- [https://www.einfochips.com/wp-content/uploads/resources/a-practical-approach-to-optimize-code-implementation.pdf](https://www.einfochips.com/wp-content/uploads/resources/a-practical-approach-to-optimize-code-implementation.pdf)
- [https://missing.csail.mit.edu/2020/debugging-profiling/](https://missing.csail.mit.edu/2020/debugging-profiling/)
- [https://www.quora.com/What-is-profiling-in-programming-and-how-do-I-get-started-in-profiling-my-source-code-in-C++](https://www.quora.com/What-is-profiling-in-programming-and-how-do-I-get-started-in-profiling-my-source-code-in-C++)
- [https://en.wikibooks.org/wiki/Optimizing_C%2B%2B/Writing_efficient_code/Performance_improving_features](https://en.wikibooks.org/wiki/Optimizing_C%2B%2B/Writing_efficient_code/Performance_improving_features)
- [https://www.reddit.com/r/cpp_questions/comments/fxrkb6/learning_to_write_efficient_c/](https://www.reddit.com/r/cpp_questions/comments/fxrkb6/learning_to_write_efficient_c/)
- [https://www.agner.org/optimize/optimizing_cpp.pdf](https://www.agner.org/optimize/optimizing_cpp.pdf)
- [https://stackoverflow.com/questions/41725613/definition-of-debugging-profiling-and-tracing#:~:text=Remote%20debugging%20is%20the%20process,analysis%20tool%20called%20a%20profiler.](https://stackoverflow.com/questions/41725613/definition-of-debugging-profiling-and-tracing#:~:text=Remote%20debugging%20is%20the%20process,analysis%20tool%20called%20a%20profiler.)
- [https://man7.org/linux/man-pages/man1/g++.1.html](https://man7.org/linux/man-pages/man1/g++.1.html)
- [https://www.linkedin.com/advice/0/whats-best-way-determine-data-structure-algorithm-right-qtw0c](https://www.linkedin.com/advice/0/whats-best-way-determine-data-structure-algorithm-right-qtw0c)
