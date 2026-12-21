Password Strength Analyser

A C programming project that analyses password strength based on different security criteria and provides suggestions to improve password security.

About the Project

Password Strength Analyser is a console-based application developed using the C programming language. It checks the characteristics of a user-entered password and evaluates its strength.

The program analyses uppercase letters, lowercase letters, numbers, special characters, whitespace and repeated consecutive characters.

Features

- Checks password length.
- Detects uppercase letters.
- Detects lowercase letters.
- Detects numeric digits.
- Detects special characters.
- Identifies whitespace.
- Detects consecutive repeated characters.
- Calculates a password strength score.
- Classifies passwords as WEAK, MEDIUM or STRONG.
- Provides suggestions to improve password security.

Technologies Used

- Programming Language: C
- Compiler: GCC
- Header Files: stdio.h, string.h, ctype.h

Password Analysis Criteria

Criteria| Description
Length| Checks password length
Uppercase| Checks A-Z
Lowercase| Checks a-z
Numbers| Checks 0-9
Special Characters| Checks symbols
Whitespace| Detects spaces
Repeated Characters| Detects consecutive repetitions

How to Run

1. Download or clone this repository.
2. Open the C source file in a C compiler.
3. Compile the program.
4. Run the executable.
5. Enter a password to analyse its strength.

Sample Output

========================================
       PASSWORD STRENGTH ANALYSER
              VERSION 2.0
========================================

Enter your password: Hello@123456

========== ANALYSIS ==========

Password Length : 12
Uppercase       : Yes
Lowercase       : Yes
Numbers         : Yes
Special Chars   : Yes
Whitespace      : Not Detected
Repeated Chars  : Not Detected

Strength Score  : 6/6
Password Strength: STRONG

========== SUGGESTIONS ==========

Excellent! All basic criteria are satisfied.

========================================

Project Version

Version 2.0 – Advanced Password Validation

Author

Developed as a C Programming Project.
