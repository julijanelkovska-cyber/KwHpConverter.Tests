# KwHpConverter.Tests



Unit tests for the \*\*KwHpConverter\*\* application, validating conversion logic between kilowatts (kW) and horsepower (HP), including edge cases and error handling.



\## 🧠 Overview

This test suite includes:

\- ✅ Valid conversions from kW to HP and vice versa

\- ⚠️ Handling of invalid or null conversion types

\- 🔍 Tests with negative input values

\- 🧩 Reflection-based invocation of private methods (for legacy compatibility)



\## 🛠️ Technologies

\- C#

\- .NET 6.0+

\- MSTest Framework

\- Microsoft.VisualStudio.TestTools.UnitTesting



\## 🧪 Test Structure

Each test method:

\- Defines input value and conversion direction

\- Calculates expected result

\- Invokes the converter method via reflection

\- Asserts the result with a tolerance for floating-point precision



\## 🚀 How to Run Tests

1\. Open the solution in Visual Studio

2\. Build the solution

3\. Open \*\*Test Explorer\*\* (`Test → Test Explorer`)

4\. Run all tests or individual methods



\## 📌 Notes

\- The main application uses `Console.ReadLine()` and is not directly testable without refactoring.

\- This test project uses reflection to access the internal conversion logic for validation purposes.



\## 🎯 Purpose

Created as part of ITAcademy training to practice unit testing, reflection, and validation of mathematical logic in C#.

