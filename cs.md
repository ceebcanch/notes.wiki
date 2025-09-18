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

  cpp
  #include <iostream>
  #include <iomanip>
  #include <string>
  using namespace std;

  int main() {
      cout << setw(10) << "thing1" << setw(10) << "thing2" << setw(10) << "thing3" << endl;
      cout << setw(10) << 10 << setw(10) << 20 << setw(10) << 30 << endl;
  }

setprecision() sets decimal precision for floating-point values.

</details> <details> <summary>IF Statements Example</summary>
#include <iostream>
using namespace std;

int main() {
    int n = -3;

    if (n > 0) {
        cout << "n is positive!" << endl;
        cout << "it's good to be positive." << endl;
    }
    else if (n < 0) {
        cout << "n is negative!" << endl;
        cout << "it's good to be negative." << endl;
    }
    else {
        cout << "n is zero." << endl;
    }
}


Curly braces {} allow multiple lines to belong to the same if/else.

</details> </details>

---

<details> <summary>📘 Mon Sep 8 2025</summary> <details> <summary>Linux/Terminal Commands</summary>

Directories

pwd → show working directory

mkdir dir → create directory

cd dir → enter directory

cd .. → go up one level

cd → go to home directory

Running Programs

g++ file.cpp → compile

./a.out → run compiled file

Renaming & Moving

mv a.out exec → rename

mv dir1/file dir2/ → move file

Other

ls, ls -s, ls -m, ls -l → list files (different views)

history → show command history

cat file.cpp → display file contents

man command → open documentation

</details> <details> <summary>Class Notes</summary>

Always name your variables clearly.

Use global constants and local variables.

To create a new project: right-click the Solution folder → add a new Project → code goes under Source Files.

C++ ignores whitespace (spaces, tabs).

getline(cin, var) reads an entire line (including spaces).

cin var; only reads non-whitespace tokens.

⚠️ Mixing cin and getline requires cin.ignore(1000, '\n'); to discard the leftover newline.

</details> </details>

---

<details> <summary>📘 Wed Sep 3 2025</summary> <details> <summary>Preliminary Notes</summary>

CS is impacted at many universities → Data Science as an alternative.

Prof. Russell is detail-oriented.

Key error types:

Compiler error (syntax error)

Runtime error

Logic error

</details> <details> <summary>Variables</summary>

Must specify type, e.g. int a = 2;.

Multiple variables at once: int a = 1, b = 2, c = 3, e;.

Type persists even if value not initialized.

</details> <details> <summary>Division & Casting</summary>
cout << static_cast<double>(b) / a << endl;


Converts b to double → prints 1.5 instead of 1.

% operator gives modulus (remainder).

</details> <details> <summary>“Lazy” Syntax</summary>

a *= 3; is shorthand for a = a * 3;.

C++ and ++C both increment, but order differs:

y = ++x; → increment, then assign.

y = x++; → assign, then increment.

</details> <details> <summary>Built-in Types</summary>

float → 7–8 decimal places

double → 15–16 decimal places

char → single characters (e.g. 'A', '\n')

bool → true / false

string → from <string> library, not built-in

</details> <details> <summary>Example Program</summary>
#include <iostream>
using namespace std;

int main () {
    int hours_worked;
    double rate_of_pay;

    cout << "hours: ";
    cin >> hours_worked;

    cout << "rate: ";
    cin >> rate_of_pay;

    cout << "pay is: " << hours_worked * rate_of_pay << endl;
}

</details> </details>

---

<details> <summary>📘 Wed Aug 27 2025</summary> <details> <summary>Syntax Basics</summary>

#include <filename> → import header

cout << "text"; → output text

<< endl or "\n" → newline

Comments:

// → single-line comment

/* ... */ → block comment

</details> <details> <summary>How Programs Work</summary>

Compiler converts C++ code → machine language code.

Errors:

Compile-time (syntax) error → code can’t run

Runtime error → happens while running

Logic error → program runs but does wrong thing

</details> </details> ```