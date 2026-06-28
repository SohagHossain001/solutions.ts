1."any"is called a type safety hole because it disables type checking in TypeScript and lets errors sneak by unnoticed.
 unknown is safer because you have to narrow its type (using checks like `typeof`) before you can use it, preventing runtime error.
"any"is called a type safety hole because it disables type checking in TypeScript and lets errors sneak by unnoticed.
 unknown is safer because you have to narrow its type (using checks like `typeof`) before you can use it, preventing runtime error.

3.
Generics enable you to write a functions or components that, can work with different data types without having to write the same code again.
They keep the original type information, so TypeScript gives type safety and catches errors while also making the code reusable.