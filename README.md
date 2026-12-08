# Z-SAT Bank System

A first-semester C++ console application that simulates basic ATM and banking operations using arrays, conditional logic, loops, and menu-driven input. This is an educational project, not a real banking service.

## Features

- Log in to sample accounts using account numbers and PINs
- Check balances, deposit funds and withdraw funds in the ATM menu
- Create, view and manage accounts within a fixed-size array
- Convert currency amounts using predefined example rates
- Check loan eligibility using simple age and income rules
- Access a rule-based, menu-driven help assistant

## Technologies

- C++ with standard console input/output (`<iostream>`)
- Arrays, loops, conditional statements, `switch` and procedural program flow

## Getting started

Use a C++ compiler from the repository root:

```bash
g++ -std=c++11 "Z-SAT Bank project.cpp" -o zsat-bank
./zsat-bank
```

On Windows, run `zsat-bank.exe` after compiling. The program starts with a numbered menu.

## Limitations

- Accounts are stored in memory and are not saved between runs.
- The account array has a fixed capacity.
- Sample PINs and account information appear in the source and program flow; this is not secure authentication.
- Exchange rates and loan eligibility rules are illustrative, not real-world financial data or decisions.

## Project context

Created as an introductory programming project to practice control flow, arrays and building a multi-option console interface. See [source code](./Z-SAT%20Bank%20project.cpp) for the implementation.
