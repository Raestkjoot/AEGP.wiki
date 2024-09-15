# Welcome to the AEGP Style Guide!

### How do we define good code?
- **Reliable:** Executable code should consistently fulfill all requirements in a predictable manner.
- **Readable:** Source code should be written in a manner that is easy to read, understand and comprehend.
- **Maintainable:** Source code should be written in a manner that is consistent, readable, simple in design, and easy to debug. The design of reusable components is encouraged. Requirements are expected to evolve over the life of a product. Thus, a system should be developed in an extensible manner.
- **Efficient:** Especially the foundational engine code should be efficient. Game engines are typically highly optimized for AAA titles and we want some experience with this style of optimization.

### Variables
- **Case:** `camelCase`
- Private member variables are prefixed with an underscore. `_example`
- Floats are always written with at least one decimal number and suffixed with f. `0.0f`

### Functions, classes, etc.
- **Case:** `PascalCase`
- Open curly braces start on the same line.
- statements (such as if, for and while) have a space before the parentheses. Functions do not.
- else starts on the same line as the closing curly brace.
```cpp
if (x) {
} else {
}

func() {
}
```

### Header files
- We want public members at the top and private at the bottom. This way a user can quickly get an overview of the public API at the top, and only look further down for implementation details.
- Similar members are grouped together
- We use `#pragma once` at the top, not old C-style `#ifdef` guards
- Default initializers for member variables should be where they are defined, rather than in the constructor. `int _num {1};` rather than `Example() : _num(1) {}`. Except for certain cases where we really want to do something specific with the constructor.

### Includes
- Try to include in .cpp files rather than header files.
- We use `""` for our own headers (also our own libraries) and `<>` for external headers, such as the standard library or glm.
- The general structure of includes is as follows:
  1. If this is a .cpp file, its corresponding header should be the first include, using `""`
  2. Then our internal headers with `""`
  3. Finally, external headers with `<>`
```cpp
#include "Example.h"

#include "A.h"
#include "B.h"

#include <spdlog/spdlog.h>

void Example::Foo() {
```

### Folders and Files
- **Case:** `PascalCase`
- Each class should be in a separate source file unless it makes sense to group several smaller classes.
- The file name should be the same as the class name
```
class Example; >> Example.cpp | Example.h
```

### Further References
- [CPP Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
- [CppCon 2019: Kate Gregory “Naming is Hard: Let's Do Better”](https://youtu.be/MBRoCdtZOYg?si=_jWJGVuYcEQTz_Rl)