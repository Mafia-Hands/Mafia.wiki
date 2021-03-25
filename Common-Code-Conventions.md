This project follows the conventions listed in the Airbnb Javascript Style Guide. Linting has also been configured to follow this convention. 
[Click Here](https://github.com/airbnb/javascript) if you would like to read the whole guide, but the most common conventions are listed below.

- We use ESLint, and a Husky pre-commit hook to enforce that.
- We also use Prettier. _PLEASE_ install the Prettier extension in your IDE (ideally Visual Studio Code), and set the configuration to our `prettierrc` file.

## Naming Conventions

### Local variable, field and function names
- Use camelCase 
    - Eg: `myVariable`

### Component, class, file names
- Use CamelCase with an upper case letter at the start 
    - Eg: `FileName`

### Global variables and constants
- Use words in all caps, separated by underscores
    - Eg: `THIS_IS_A_CONST`

### Variable Names
- Use descriptive variable names
- Not too long, max of 2-3 English words

<br />

## Indentation and Spacing

### Indentation
- 1 tab is auto replaced by 4 spaces (configure IDE settings)
- Indent all component hierarchies and nesting (if statements, loops, etc.) appropriately to show the different levels

### Spacing
- No space to be left between the brackets () and input parameters to a function, loop, etc. 
    ```js
    function testFunction(String s)
    ```
    ```js
    for(i = 0; i < array.length; i++)
    ```

- Spaces to be left inside the curly braces when supplying a prop
    ```js
    function ReactComponent({ articles })
    ```

### Empty Lines
- Leave 1 empty line before and after a function
- Leave an empty line at the end of a file
- Group variables together (wherever it makes sense) without any empty lines in between variable declarations

<br />

## Braces and Semicolons

### Braces
- Opening braces for functions and loops to be placed on the same line as the function/loop declaration 
    ```js
    function testFunction {
        console.log("HELLO");
    }
    ```

### Semicolons
- Add a semicolon after each line of code (apart from when not required, for example after function signatures)
- Eg: `console.log("HELLO");`

<br />

## Length and Width Constraints

### File Length
- Try and keep all files to less than 200 LOC for better readability and easier code reviews

### Function Length
- Try and limit functions to 30 LOC (unless absolutely necessary) 

### Line Width
- Limit the line length to a max of 120 characters

<br />

##  Comments
- Use single line comments for inline commenting or for explaining a single line of code (leave a space after the //)
    ```js
    // This is a comment
    ```

- Use multi line comments for comments above function declarations, at the top of the file or for having explanations longer than one line
    ```js
    /* This is a 
       multi-line 
       comment */
    ```

<br />

## Package Management

### Package Names
- Package names must be in lower case
    - Eg: `enums`

### File Hierarchy
- Keep files which belong together in the same folder/package and use a good package structure with sub packages if required
- Don't have too many files in the same package unless absolutely required (for example more than 7-8 files)