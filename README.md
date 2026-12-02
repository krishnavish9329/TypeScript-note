# TypeScript Notes – Complete Beginner Guide

A beginner-friendly TypeScript learning guide covering basic concepts, data types, compiler configuration, type inference, type annotations, arrays, tuples, enums, union and intersection types, functions, object types, interfaces, type narrowing, generics, and utility types.

---

# 1. What is TypeScript?

**TypeScript (TS)** is a programming language built on top of JavaScript that adds static typing and other development features to JavaScript.

### In Simple Words

TypeScript is JavaScript with extra features that help you write cleaner, safer, and more maintainable code.

- Developed by Microsoft.
- It is a superset of JavaScript.
- It supports static typing.
- It helps identify errors during development.
- TypeScript code is compiled into JavaScript.

### Why Do We Need TypeScript?

We need TypeScript because it helps us catch type-related errors during development.

JavaScript allows variables to hold different types of values, while TypeScript helps us define and maintain expected data types.

---

# 2. JavaScript vs TypeScript

| Feature | JavaScript | TypeScript |
|---|---|---|
| Typing | Dynamic | Static (optional) |
| Error Detection | Mostly runtime | Compile-time type checking |
| Interfaces | Not supported natively | Supported |
| Type Safety | Less | More |
| Learning Curve | Easy | Slightly harder |
| Browser Support | Directly supported | Compiles to JavaScript |
| Compilation | Not required | Requires transpilation |

---

# 3. Data Types in TypeScript

TypeScript provides different data types to define what kind of values a variable can store.

### Main TypeScript Data Types

1. `number` – Numbers
2. `string` – Text
3. `boolean` – True or False
4. `any` – Any value without type safety
5. `unknown` – Any value with type checking
6. `void` – No meaningful return value
7. `never` – Represents values that never occur
8. `array` – Collection of values
9. `object` – Key-value pairs
10. `tuple` – Fixed types and positions
11. `enum` – Named constants
12. `union` – Multiple allowed types

---

# 4. What is tsconfig.json in TypeScript?

`tsconfig.json` is a configuration file that tells the TypeScript compiler (`tsc`) how to compile and check your TypeScript code.

### In Simple Words

Imagine you have a TypeScript project with 100 files. The TypeScript compiler needs to know:

- Which files should it compile?
- Where should it save the compiled JavaScript files?
- Which JavaScript version should it generate?
- How strictly should it check your code?
- Should it allow certain types of errors?

All these instructions are defined in `tsconfig.json`.

### Interview Definition

"tsconfig.json is the configuration file of a TypeScript project. It tells the TypeScript compiler which files to compile, which JavaScript version to target, where to generate output files, and which type-checking rules to apply. It helps maintain consistent compiler settings across the entire project."

---

# 5. How to Create tsconfig.json?

Use the following command:

```bash
npx tsc --init
```

This command generates a `tsconfig.json` file in your project.

---

# 6. TypeScript Compiler (tsc)

The **TypeScript Compiler (tsc)** is a tool that checks TypeScript code and compiles it into JavaScript code.

### In Simple Words

You write TypeScript → `tsc` checks and compiles it → JavaScript is generated.

Browsers and Node.js execute JavaScript, not TypeScript directly.

### Example

Create a file named `index.ts`:

```typescript
let username: string = "Krishna";

console.log(username);
```

Compile the TypeScript file:

```bash
npx tsc index.ts
```

Output file: `index.js`

Run the generated JavaScript:

```bash
node index.js
```

---

# 7. Type Inference in TypeScript

**Type Inference** is a feature in TypeScript that automatically detects the data type of a variable based on the value assigned to it.

### In Simple Words

You don't always need to explicitly write the data type. TypeScript can understand the type automatically.

### Without Type Inference (Explicit Typing)

```typescript
let username: string = "Krishna";
let age: number = 22;
let isDeveloper: boolean = true;
```

Here, we explicitly define the data types.

### With Type Inference (Implicit Typing)

```typescript
let username = "Krishna";
let age = 22;
let isDeveloper = true;
```

Here, TypeScript automatically identifies:

- `username` → string
- `age` → number
- `isDeveloper` → boolean

### Interview Definition

"Type Inference is a TypeScript feature that automatically determines the type of a variable, function return value, or expression based on the available information, without requiring explicit type annotations."

---

# 8. Type Annotations in TypeScript

**Type Annotations** are used to explicitly specify the data type of a variable, function parameter, function return value, or object property in TypeScript.

### In Simple Words

Type Annotations tell TypeScript what type of data a variable should accept.

We use a colon (`:`) to define a type.

### Example

```typescript
let username: string = "Krishna";
let age: number = 23;
let isDeveloper: boolean = true;
```

---

# 9. Basic Data Types in TypeScript

## 9.1 String

The `string` data type is used to store text values.

```typescript
let username: string = "Krishna";

console.log(username);
```

## 9.2 Number

The `number` data type is used to store numeric values, including integers and decimal numbers.

```typescript
let age: number = 23;
let price: number = 99.99;

console.log(age);
console.log(price);
```

## 9.3 Boolean

The `boolean` data type stores only two values: `true` or `false`.

```typescript
let isDeveloper: boolean = true;
let isLoggedIn: boolean = false;

console.log(isDeveloper);
console.log(isLoggedIn);
```

## 9.4 Null

`null` represents the intentional absence of a value.

### In Simple Words

When you want to indicate that a variable currently has no value, you can assign `null` to it.

### Examples

- A user has no profile picture.
- An employee has no manager assigned.
- An API response has no data.
- A selected item has been cleared.

```typescript
let name: string | null = "Krishna";

name = null;       // Allowed
name = "Krishna";  // Allowed
```

## 9.5 Undefined

`undefined` represents a value that has not been assigned.

### In Simple Words

When a variable exists but doesn't have an assigned value, its value is usually `undefined`.

### Examples

- A variable is declared but no value is assigned.
- An object property does not exist.
- A function does not return anything explicitly.
- An API response is missing an optional field.

```typescript
let age: string | undefined;

console.log(age); // Output: undefined
```

### Interview Definition

"`undefined` is a primitive value that indicates a variable has not been assigned a value or a property is missing. In TypeScript, with strictNullChecks enabled, we need to explicitly include undefined in a variable's type if we want it to accept undefined."

## 9.6 Any

`any` is a special TypeScript data type that allows a variable to store values of any data type without generating type errors.

### Example

```typescript
let data: any = "Krishna";

data = 22;
data = true;
data = [10, 20, 30];
data = { name: "Krishna" };
data = null;
data = undefined;

console.log(data);
```

### Why Should We Avoid any?

```typescript
let username: any = "Krishna";

console.log(username.toUpperCase()); // Works

console.log(username.toFixed(2)); // Runtime Error
```

The first statement works because strings have the `toUpperCase()` method.

But the second statement causes a runtime error because strings don't have the `toFixed()` method.

**Problem:** TypeScript doesn't catch this mistake because the variable is declared as `any`.

### Interview Definition

"`any` is a special TypeScript type that allows a variable to hold values of any data type. It disables most type checking for that variable, so TypeScript cannot catch many type-related errors. Therefore, it should be avoided when possible."

## 9.7 Unknown

`unknown` is a data type that allows you to store values of any data type, but requires you to check the type before performing operations on that value.

### In Simple Words

`unknown` accepts any value, but TypeScript doesn't allow you to use that value until you verify its data type.

It is a safer alternative to `any`.

### Example

```typescript
let data: unknown = "Krishna";

if (typeof data === "string") {
    console.log(data.toUpperCase());
}
```

### Difference Between any and unknown

| any | unknown |
|---|---|
| Accepts any value | Accepts any value |
| No meaningful type safety | Type safety is maintained |
| Allows operations without checking | Requires type checking before operations |
| Less safe | More safe |

### Interview Definition

"`unknown` is a special TypeScript type that can hold values of any data type. Unlike `any`, it does not allow us to perform operations directly on the value without first checking or narrowing its type. It provides better type safety and is useful when handling dynamic or external data."

## 9.8 Void

`void` is used to indicate that a function does not return a meaningful value.

### Example 1

```typescript
function greet(): void {
    console.log("Hello Krishna");
}

greet();
```

### Example 2

```typescript
function displayUser(name: string): void {
    console.log(`Welcome ${name}`);
}

displayUser("Krishna");

// Output: Welcome Krishna
```

### Interview Definition

"`void` is a TypeScript type primarily used as a function return type. It indicates that a function does not return a meaningful value. It is commonly used with functions that perform actions such as logging messages, updating data, or handling events."

## 9.9 Never

`never` represents a value that never occurs.

### In Simple Words

`never` is used when a function never completes normally or when a variable cannot have any possible value.

### Common Use Cases

- Functions that always throw errors.
- Functions that never stop executing.
- Exhaustive type checking.
- Handling impossible conditions in TypeScript.

### Example 1: Function That Throws an Error

```typescript
function throwError(): never {
    throw new Error("Something went wrong!");
}
```

### Example 2: Infinite Loop

```typescript
function infiniteLoop(): never {
    while (true) {
        console.log("Running...");
    }
}
```

## 9.10 Object

The `object` type is used to represent non-primitive values, such as objects, arrays, and functions.

In TypeScript, we can define the structure of an object by specifying its properties and their types.

### Example

```typescript
let user: {
    name: string;
    age: number;
    email: string;
    isActive: boolean;
} = {
    name: "Krishna",
    age: 23,
    email: "krishna@example.com",
    isActive: true
};
```

### Optional Properties (?)

Sometimes an object property is not required. We can use `?` to make a property optional.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
    age?: number;
};
```

### Object Using type (Recommended)

Instead of writing the object structure repeatedly, you can create a reusable type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
    age?: number;
};

let user1: User = {
    id: 1,
    name: "Krishna",
    email: "krishna@example.com"
};

let user2: User = {
    id: 2,
    name: "Rahul",
    email: "rahul@example.com",
    age: 25
};
```

### Object Using interface

You can also define object structures using an interface.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "Krishna",
    email: "krishna@example.com"
};
```

---

# 10. Arrays in TypeScript

An **Array** is used to store multiple values in a single variable.

In TypeScript, we can define the data type of array elements.

### Method 1: Using Type[]

```typescript
let numbers: number[] = [10, 20, 30, 40];

let names: string[] = ["Krishna", "Rahul", "Amit"];

console.log(numbers);
console.log(names);
```

### Method 2: Using Array<type>

```typescript
let numbers: Array<number> = [10, 20, 30];

let names: Array<string> = ["Krishna", "Rahul"];
```

### Array of Objects

```typescript
type User = {
    id: number;
    name: string;
};

let users: User[] = [
    {
        id: 1,
        name: "Krishna"
    },
    {
        id: 2,
        name: "Rahul"
    }
];

console.log(users);
```

### Mixed Type Array Using Union

```typescript
let data: (string | number)[] = [
    "Krishna",
    22,
    "Rahul",
    25
];
```

---

# 11. Tuples in TypeScript

A **Tuple** is a special type of array in TypeScript where you define the type of each element at a specific position.

In a normal array, all elements usually have the same type. In a tuple, different positions can have different types.

### Example

```typescript
let user: [number, string, boolean] = [
    101,
    "Krishna",
    true
];
```

Here:

- First position → number
- Second position → string
- Third position → boolean

### Tuple with Optional Elements

We can make tuple elements optional using `?`.

```typescript
let user: [number, string, boolean?];

user = [101, "Krishna"];

user = [102, "Rahul", true];
```

### Named Tuples

Named tuples allow us to provide meaningful names to tuple elements.

```typescript
let user: [
    id: number,
    name: string,
    isActive: boolean
] = [101, "Krishna", true];
```

### Readonly Tuple

A readonly tuple does not allow modification of its elements.

```typescript
let user: readonly [number, string] = [
    101,
    "Krishna"
];

console.log(user[0]); // Valid

// user[0] = 102; // Error
// user.push(103); // Error
```

---


---

# 12. Enums in TypeScript

An **Enum (Enumeration)** is a way to define a set of named constants.

Instead of using random values throughout your code, you define a collection of meaningful names representing predefined values.

### Numeric Enum

```typescript
enum Status {
    Pending,
    Approved,
    Rejected
}

let currentStatus: Status = Status.Pending;

console.log(currentStatus); // Output: 0
```

By default, TypeScript assigns numeric values starting from `0`.

- `Pending = 0`
- `Approved = 1`
- `Rejected = 2`

### Enum with Custom Numeric Values

You can assign custom numeric values to enum members.

```typescript
enum Status {
    Pending = 10,
    Approved = 20,
    Rejected = 30
}
```

If you assign a value to one member, the next numeric member automatically increments from that value.

```typescript
enum Status {
    Pending = 5,
    Approved, // 6
    Rejected  // 7
}
```

### String Enum (Important)

Instead of numeric values, you can assign strings.

```typescript
enum Status {
    Pending = "PENDING",
    Approved = "APPROVED",
    Rejected = "REJECTED"
}

let currentStatus: Status = Status.Pending;

console.log(currentStatus); // PENDING
```

### Enum Restricts Allowed Values

A variable typed with an enum can only be assigned one of the values defined by that enum.

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

let direction: Direction = Direction.Up;

// direction = 10; // Error
```

### Numeric Enum Reverse Mapping

Numeric enums support reverse mapping. You can access the member name using its numeric value.

```typescript
enum Status {
    Pending,
    Approved,
    Rejected
}

console.log(Status.Pending); // 0
console.log(Status[0]);       // Pending
```

String enums do not provide this reverse mapping.

### Const Enum (Advanced)

TypeScript also supports `const enum`.

```typescript
const enum Direction {
    Up = 1,
    Down = 2,
    Left = 3,
    Right = 4
}

let direction: Direction = Direction.Up;
```

Unlike regular enums, `const enum` values are generally inlined during compilation, so they do not create a normal enum object at runtime.

However, `const enum` can have compatibility issues with certain build tools and library configurations. As a beginner, you do not need to use it yet.

---

# 13. Union Types (`|`) in TypeScript

A **Union Type** allows a variable to store values of more than one specified type.

In simple words, instead of saying a variable can only be a string or only a number, you can allow it to be either a string OR a number.

### Example

```typescript
let value: string | number;

value = "Krishna"; // Valid
value = 100;       // Valid
// value = true;   // Error
```

### Type Narrowing (Very Important)

When a variable has multiple possible types, TypeScript sometimes does not know which type you are currently using.

You need to narrow the type before performing type-specific operations.

The following code gives an error because `value` might be a number, and numbers do not have the `toUpperCase()` method.

```typescript
function printValue(value: string | number) {
    // console.log(value.toUpperCase()); // Error
}
```

### Solution: Use `typeof`

```typescript
function printValue(value: string | number) {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}

printValue("Krishna"); // KRISHNA
printValue(100);       // 100.00
```

`typeof` helps TypeScript identify the current type of the value. This process is called **type narrowing**.

---

# 14. Intersection Types (`&`) in TypeScript

An **Intersection Type** combines multiple types into one type.

In simple words, a value using an intersection type must contain the properties required by all the combined types.

### Example

```typescript
type User = {
    name: string;
};

type Employee = {
    salary: number;
};

type EmployeeDetails = User & Employee;

const employee: EmployeeDetails = {
    name: "Krishna",
    salary: 50000
};
```

Here:

- `User` requires the `name` property.
- `Employee` requires the `salary` property.
- `EmployeeDetails` requires both properties.

---

# 15. Type Annotations in Variables

Type annotations tell TypeScript what type of value a variable is allowed to store.

We use a colon (`:`) to specify the type.

### Example

```typescript
let name: string = "Krishna";

name = "Rahul"; // Valid
// name = 100;  // Error
```

### Number Array

```typescript
let numbers: number[] = [10, 20, 30, 40];

numbers.push(50);   // Valid
// numbers.push("50"); // Error
```

### Alternative Array Syntax

You can also use `Array<type>` syntax.

```typescript
let names: Array<string> = ["Krishna", "Rahul"];

let numbers: Array<number> = [10, 20, 30];
```

---

# 16. Functions in TypeScript

TypeScript allows you to define the types of function parameters and return values.

This helps ensure that functions receive the expected arguments and return the expected type.

### Function Parameters and Return Type

```typescript
function greet(name: string, age?: number): string {
    return `Hello ${name}`;
}

greet("Krishna");     // Valid
greet("Krishna", 22); // Valid
```

In this example:

- `name: string` means the `name` parameter must be a string.
- `age?: number` means `age` is an optional number parameter.
- `: string` after the parentheses defines the function's return type.

### Optional Parameters (`?`)

Use `?` after a parameter name when that parameter is optional.

```typescript
function displayUser(name: string, age?: number): void {
    console.log(name, age);
}

displayUser("Krishna");
displayUser("Krishna", 22);
```

### Function Return Types

You can explicitly define the type of value a function returns.

```typescript
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20)); // 30
```

### Rest Parameters

Rest parameters allow a function to accept multiple arguments as an array.

```typescript
function calculateTotal(...prices: number[]): number {
    return prices.reduce((total, price) => total + price, 0);
}

console.log(calculateTotal(100, 200));             // 300
console.log(calculateTotal(100, 200, 300));        // 600
console.log(calculateTotal(10, 20, 30, 40, 50));   // 150
```

### Anonymous Functions

An anonymous function is a function without a name. It can be assigned to a variable.

```typescript
const add = function (a: number, b: number): number {
    return a + b;
};

console.log(add(10, 20)); // 30
```

### Callback Functions

A **Callback Function** is a function that is passed as an argument to another function and is executed later by that function.

In simple words, one function calls another function when a particular task is completed or an event occurs.

```typescript
function calculate(
    a: number,
    b: number,
    callback: (result: number) => void
): void {
    const result = a + b;
    callback(result);
}

calculate(10, 20, function (result: number) {
    console.log("Total:", result);
});
```

### Callback Using Type Alias

If you use the same callback structure multiple times, you can define a reusable type alias.

```typescript
type Callback = (message: string) => void;

function sendMessage(callback: Callback): void {
    callback("Message sent successfully");
}

sendMessage((message) => {
    console.log(message);
});
```

---

# Learning Progress

- [x] What is TypeScript?
- [x] JavaScript vs TypeScript
- [x] Data Types Overview
- [x] tsconfig.json
- [x] TypeScript Compiler (tsc)
- [x] Type Inference
- [x] Type Annotations
- [x] Basic Data Types
- [x] Arrays
- [x] Tuples
- [x] Enums
- [x] Union Types
- [x] Type Narrowing with `typeof`
- [x] Intersection Types
- [x] Variable Type Annotations
- [x] Function Parameters and Return Types
- [x] Optional and Rest Parameters
- [x] Anonymous Functions
- [x] Callback Functions
- [x] Callback Type Aliases
- [x] Function Overloads
- [x] Object Types
- [x] Interfaces
- [x] Type Narrowing (`typeof`, `instanceof`, `in`)
- [x] `keyof` Operator
- [x] Generics
- [x] Utility Types: `Partial`, `Pick`, and `Omit`

**More topics to learn:** Declaration Files (`.d.ts`), Advanced Utility Types, Classes, Modules, Type Assertions, Literal Types, Type Guards, and Advanced TypeScript.

---

**Author:** Krishna Kumar Vishwakarma

**Language:** TypeScript

**Level:** Beginner


---

# 17. Function Overloads in TypeScript

**Function Overloading** allows you to define multiple signatures for the same function. This lets a function accept different combinations of parameters and provide specific return types based on the arguments passed to it.

### In Simple Words

One function can behave differently depending on the arguments passed to it.

### Basic Example

```typescript
function getValue(value: string | number): string | number {
    return value;
}

const result = getValue(100);
```

### Understanding the Three Parts of Function Overloads

1. **Overload signatures** define the supported ways to call the function.
2. **Implementation signature** contains the actual function body and handles the supported cases.
3. The implementation signature is not directly available as a public call signature.

```typescript
// 1. Overload signature
function add(a: number, b: number): number;

// 2. Another overload signature
function add(a: string, b: string): string;

// 3. Implementation signature
function add(
    a: number | string,
    b: number | string
): number | string {
    if (typeof a === "number" && typeof b === "number") {
        return a + b;
    }

    if (typeof a === "string" && typeof b === "string") {
        return a + b;
    }

    throw new Error("Invalid arguments");
}

const sum = add(10, 20);          // number
const message = add("Hello ", "TS"); // string
```

### Interview Definition

"Function overloading in TypeScript allows us to define multiple function signatures for a single function implementation. It enables a function to accept different parameter combinations while providing specific return types based on the arguments passed."

---

# 18. Object Types in TypeScript

An object stores data in key-value pairs. TypeScript allows us to define the structure of an object and specify the data type of each property.

### Object Type Syntax

```typescript
let variableName: {
    property1: type;
    property2: type;
};
```

### Example

```typescript
let user: {
    name: string;
    age: number;
    email: string;
} = {
    name: "Krishna",
    age: 23,
    email: "krishna@gmail.com"
};
```

### Optional Properties (`?`)

Use `?` when an object property is not required.

```typescript
type User = {
    id: number;
    name: string;
    phone?: number;
};

const user: User = {
    id: 1,
    name: "Krishna"
};
```

### Readonly Properties

The `readonly` keyword prevents a property from being reassigned after the object is created.

```typescript
type User = {
    readonly id: number;
    name: string;
};

const user: User = {
    id: 101,
    name: "Krishna"
};

user.name = "Rahul"; // Allowed
// user.id = 102;    // Error
```

### Index Signature (Dynamic Object Properties)

An index signature allows an object to have dynamic property names when you do not know all property names in advance, but you know the type of their values.

```typescript
type Scores = {
    [subject: string]: number;
};

const studentScores: Scores = {
    Maths: 90,
    English: 85,
    Science: 95
};
```

### Extending Object Types with Interfaces

You can reuse one interface inside another using `extends`.

```typescript
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    department: string;
}

const employee: Employee = {
    name: "Krishna",
    age: 23,
    employeeId: 101,
    department: "Development"
};

// Employee also contains the name and age properties from Person.
```

### Combining Object Types with Intersection (`&`)

You can combine multiple types using the intersection operator.

```typescript
type Person = {
    name: string;
};

type Employee = {
    employeeId: number;
};

type Developer = Person & Employee;

const developer: Developer = {
    name: "Krishna",
    employeeId: 101
};
```

---

# 19. What is an Interface in TypeScript?

An **interface** defines the structure of an object. It specifies which properties an object should have and the types of those properties.

An interface can describe:
- Required properties.
- Optional properties.
- Readonly properties.
- Nested objects.
- Function structures.
- Dynamic properties through index signatures.

### Basic Interface

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "Krishna",
    email: "krishna@gmail.com"
};
```

### Optional and Readonly Properties

```typescript
interface User {
    readonly id: number;
    name: string;
    phone?: number;
}

const user: User = {
    id: 101,
    name: "Krishna"
};

// user.id = 102; // Error: id is readonly
user.name = "Rahul"; // Allowed
```

### Interface Inheritance (`extends`)

An interface can extend one or more interfaces and reuse their properties.

```typescript
interface Person {
    name: string;
}

interface Employee {
    salary: number;
}

interface Developer extends Person, Employee {
    skills: string[];
}

const developer: Developer = {
    name: "Krishna",
    salary: 50000,
    skills: ["JavaScript", "React", "TypeScript"]
};
```

### Interface Declaration Merging

TypeScript allows multiple declarations with the same interface name to be merged into one interface.

```typescript
interface User {
    name: string;
}

interface User {
    age: number;
}

const user: User = {
    name: "Krishna",
    age: 23
};
```

### Interfaces with Functions

An interface can describe the structure of a function.

```typescript
interface Calculator {
    (a: number, b: number): number;
}

const add: Calculator = (a, b) => {
    return a + b;
};

console.log(add(10, 20)); // 30
```

### Index Signature in an Interface

An index signature allows an object to have dynamic property names when the value type is known.

```typescript
interface Marks {
    [key: string]: number;
}

let studentMarks: Marks = {
    Krishna: 85,
    Rahul: 90,
    Amit: 78
};

console.log(studentMarks);
```

---

# 20. Type Narrowing in TypeScript

**Type Narrowing** means reducing a variable's possible types to a more specific type using conditions or checks.

For example, if a variable can be either a string or a number, TypeScript needs to know which type it is before allowing type-specific operations.

### Example Using `typeof`

```typescript
let value: string | number = "Krishna";

if (typeof value === "string") {
    console.log(value.toUpperCase());
} else {
    console.log(value.toFixed(2));
}
```

### Common Type-Narrowing Techniques

#### 1. `typeof`

Use `typeof` to check primitive types such as `string`, `number`, and `boolean`.

```typescript
function printValue(value: string | number) {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}
```

#### 2. `instanceof`

Use `instanceof` to check whether an object belongs to a particular class.

```typescript
class Car {
    drive() {
        console.log("Car is driving");
    }
}

class Bike {
    ride() {
        console.log("Bike is riding");
    }
}

function startVehicle(vehicle: Car | Bike) {
    if (vehicle instanceof Car) {
        vehicle.drive();
    } else {
        vehicle.ride();
    }
}

startVehicle(new Car());
startVehicle(new Bike());
```

#### 3. `in`

Use the `in` operator to check whether an object contains a particular property.

```typescript
type Admin = {
    name: string;
    permissions: string[];
};

type Employee = {
    name: string;
    department: string;
};

function getDetails(user: Admin | Employee) {
    if ("permissions" in user) {
        console.log(user.permissions);
    } else {
        console.log(user.department);
    }
}

getDetails({
    name: "Krishna",
    permissions: ["read", "write"]
});
```

### Interview Definition

"Type Narrowing is a TypeScript feature that allows the compiler to determine a more specific type of a variable within a particular code block using runtime checks such as `typeof`, `instanceof`, `in`, and equality checks."

---

# 21. `keyof` Operator in TypeScript

The `keyof` operator extracts the property names (keys) of an object type and creates a union of those keys.

### In Simple Words

`keyof` gives us all the allowed property names of an object as a TypeScript type.

### Example

```typescript
interface User {
    name: string;
    age: number;
    email: string;
}

type UserKeys = keyof User;

let key: UserKeys;

key = "name";  // Valid
key = "age";   // Valid
key = "email"; // Valid
// key = "phone"; // Error
```

Here, `UserKeys` is equivalent to:

```typescript
type UserKeys = "name" | "age" | "email";
```

---

# 22. Generics in TypeScript

**Generics** allow us to create reusable functions, classes, and types that work with different data types while maintaining type safety.

### In Simple Words

Instead of writing separate functions for strings, numbers, and booleans, we can write one generic function that works with all of them.

### Basic Generic Function

```typescript
function getValue<T>(value: T): T {
    return value;
}

const name = getValue<string>("Krishna");
const age = getValue<number>(25);
const isActive = getValue<boolean>(true);

console.log(name);     // Krishna
console.log(age);      // 25
console.log(isActive); // true
```

`T` is a type parameter. TypeScript uses it to keep track of the type passed to the function.

### Generics with Arrays

Suppose you want a function that returns the first element of an array.

**Without Generics:**

```typescript
function getFirst(items: any[]): any {
    return items[0];
}
```

Problem: `any` removes useful type checking.

**With Generics:**

```typescript
function getFirst<T>(items: T[]): T {
    return items[0];
}

const firstName = getFirst(["Krishna", "Rahul"]);
const firstNumber = getFirst([10, 20, 30]);
```

### Multiple Generic Parameters

You can use more than one generic type parameter.

```typescript
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const result = pair("Krishna", 25); // ["Krishna", 25]
```

### Generics with Interfaces

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}

interface User {
    id: number;
    name: string;
}

interface Product {
    id: number;
    price: number;
}

const userResponse: ApiResponse<User> = {
    success: true,
    data: {
        id: 101,
        name: "Krishna"
    },
    message: "User fetched successfully"
};

const productResponse: ApiResponse<Product> = {
    success: true,
    data: {
        id: 201,
        price: 1500
    },
    message: "Product fetched successfully"
};
```

### Generics with Type Aliases

```typescript
type Result<T> = {
    data: T;
    loading: boolean;
    error: string | null;
};

type UserResult = Result<User>;
type ProductResult = Result<Product>;
```

---

# 23. Utility Type: `Partial<T>`

`Partial<T>` makes all properties of a type optional.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UpdateUser = Partial<User>;
```

`UpdateUser` is equivalent to:

```typescript
type UpdateUser = {
    id?: number;
    name?: string;
    email?: string;
};
```

This is useful when updating only some properties of an existing object.

---

# 24. Utility Type: `Pick<T, K>`

`Pick` selects specific properties from an existing type.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type UserProfile = Pick<User, "id" | "name">;
```

`UserProfile` becomes:

```typescript
type UserProfile = {
    id: number;
    name: string;
};
```

---

# 25. Utility Type: `Omit<T, K>`

`Omit` does the opposite of `Pick`. It removes selected properties from an existing type.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type PublicUser = Omit<User, "password">;
```

`PublicUser` becomes:

```typescript
type PublicUser = {
    id: number;
    name: string;
    email: string;
};
```

---

# 26. Declaration Files (`.d.ts`) in TypeScript

This topic was listed in the update text, but no explanation or example was included there. Detailed notes still need to be added.
