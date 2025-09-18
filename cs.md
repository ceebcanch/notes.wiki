# C++ Lecture Notes

---

<details>
<summary>📘 Wed Sep 17</summary>

  <details>
  <summary>Problem Solving</summary>

  - We solved two problems in class.
  - `&&` has **higher precedence** than `||`.  
  - **Solution:** Always put parentheses around conditions.  
  - Break down the problem: *what questions need to be asked first?*

  </details>

  <details>
  <summary>Key Definitions</summary>

  - **Declaration**: Tells the compiler that a variable (or function) exists, but doesn’t necessarily allocate storage.  
  - **Definition**: Allocates storage (for variables) or provides the implementation (for functions).  
  - **Initialization**: Assigns an initial value at the time of definition.  

  </details>

</details>

---

<details>
<summary>📘 Mon Sep 15</summary>

  <details>
  <summary>IF Statements</summary>

  - Two types of IF usage:  
    1. **If/Else Chain** (checks step-by-step, stops at first true condition)  
    2. **Independent Ifs** (checks all conditions, even after one is true)  

  - Logical operators:  
    - `&&` → AND  
    - `||` → OR  

  - Instead of writing `var = true`, you can just write `if (var)` since it evaluates to true automatically.  

  </details>

  <details>
  <summary>Logic & Quiz</summary>

  - Logic is **extremely important**: build both the code *and* the logic behind it.  
  - Quiz #1 will cover **basics**.  
  - There is a **practice quiz** with random questions each attempt.  

  </details>

</details>

---

<details>
<summary>📘 Wed Sep 10 2025</summary>

  <details>
  <summary>Formatting Output</summary>

  - Use `setw(n)` to align strings/numbers into columns.  
  - Example:  

  ```cpp
  #include <iostream>
  #include <iomanip>
  #include <string>
  using namespace std;

  int main() {
      cout << setw(10) << "thing1" << setw(10) << "thing2" << setw(10) << "thing3" << endl;
      cout << setw(10) << 10 << setw(10) << 20 << setw(10) << 30 << endl;
  }```