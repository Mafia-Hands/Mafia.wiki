## Naming Conventions

### Component, class, file, local variable, field and function names
- Use camelCase 

### Global variables and constants
- Use words in all caps, separated by underscores
- Eg: `THIS_IS_A_CONST`

### Variable Names
- Use descriptive variable names
- Not too long, max of 2-3 English words


## Indentation and Spacing

### Indentation
- 1 tab is auto replaced by 4 spaces (configure IDE settings)
- Indent all component hierarchies and nesting (if statements, loops, etc.) appropriately to show the different levels

### Spacing
- No space to be left between the brackets () and input parameters to a function, loop, etc. 
- Eg: `function testFunction(String s)`
- Eg: `for(i = 0; i < array.length; i++)`

- Spaces to be left inside the curly braces when supplying a prop
- Eg: function ReactComponent({ articles })

### Empty Lines
- Leave 1 empty line before and after a function
- No empty line at the end of a file
- Group variables together (wherever it makes sense) without any empty lines in between variable declarations

#### Linter
- Use the same IDE linter


## Braces and Semicolons

### Braces
- Opening braces for functions and loops to be placed on the same line as the function/loop declaration 
- Eg: `function testFunction {
        console.log("HELLO"); 
      }`

### Semicolons
- Add a semicolon after each line of code (apart from when not required, for example after function signatures)
- Eg: console.log("HELLO"); 


## Length and Width Constraints

### File Length
- Try and keep all files to less than 200 LOC for better readability and easier code reviews

### Function Length
- Try and limit functions to 30 LOC (unless absolutely necessary) 

### Line Width
- Limit the line length to a max of 120 characters


##  Comments
- Use single line comments for inline commenting or for explaining a single line of code (leave a space after the //)
- Eg: // This is a comment

- Use multi line comments for comments above function declarations, at the top of the file or for having explanations longer than one line
- Eg: /* JavaScript
         code  */


## Package Management

### File Hierarchy
- Keep files which belong together in the same folder/package and use a good package structure with sub packages if required
- Don't have too many files in the same package unless absolutely required (for example more than 7-8 files)