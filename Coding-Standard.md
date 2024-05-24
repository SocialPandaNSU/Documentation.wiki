# Coding Standards: (Golang)
## File Naming

- Use lowercase letters.
- Separate words with underscores (`_`).
- Use `.go` extension for Go source files.

Correct: my_file.go
Incorrect: MyFile.go, myFile.go

## Variable Naming

- Use camelCase for variables and functions.
- Use PascalCase for exported names.
- Use ALL_CAPS for constants.
- Be descriptive but concise.

Example:<br> 
var userName string<br> 
const MAX_RETRIES = 3<br> 

## Function Naming

- Use camelCase for functions.
- Use PascalCase for exported functions.
- Use meaningful names that describe the function’s purpose.

Example:<br>
func calculateTotal() int { ... }<br>
func ExportData() error { ... }<br>


# Coding Standards: (Dart)
## File Naming

- Use lowercase letters.
- Separate words with underscores (`_`).
- Use `.dart` extension for Dart source files.

Correct: my_file.dart  
Incorrect: MyFile.dart, myFile.dart

## Variable Naming

- Use camelCase for variables and functions.
- Use PascalCase for class names.
- Use ALL_CAPS for constants
- Be descriptive but concise.

Example:<br> 
var userName = 'John';<br> 
const MAX_RETRIES = 3;<br> 

## Function Naming

- Use camelCase for functions.
- Use PascalCase for class names.
- Use meaningful names that describe the function’s purpose.

Example:<br>
void calculateTotal() { ... }<br>

## Comments

- Write comments for library-level declarations, public functions, and any complex logic.
- Use full sentences with proper punctuation.

Example:<br>
// Library foo provides utilities for handling foo operations.<br>
// Adds two integers and returns the result.<br>
int add(int a, int b) {<br>
    return a + b;<br>
}

