1. What Is the Use of Enums in TypeScript?
Answer: Enums in TypeScript are a robust feature that enables developers to create a collection of named constants, enhancing the readability, maintainability, and reliability of code. 
Rather than relying on magic strings or arbitrary numbers throughout an application, enums offer a meaningful way to represent a fixed set of related values, such as days of the week, user roles, or HTTP status codes. 
Enums make code clearer and ensure that only appropriate values are utilized in the correct context. TypeScript supports two primary types of enums: numeric enums and string enums. 
Numeric enums automatically assign sequential numbers starting from 0, while string enums allocate specific string values to each member, making the output more 
understandable and suitable for debugging or serialization.
 Numeric Enum Example:
 enum Direction {
  Up,       
  Down,     
  Left,     
  Right     
}
const move = Direction.Left; 

String Enum Example:
enum Status {
  Pending = "PENDING",
  InProgress = "IN_PROGRESS",
  Completed = "COMPLETED"
}
const currentStatus = Status.Completed;

To conclude, enums ensure a predetermined set of values in your code, enhancing type safety, supporting autocomplete, and simplifying logic. 
The choice between numeric and string enums hinges on whether you value compactness or clarity.

2. What is the use of the keyof keyword in TypeScript? Could you provide an example?
In TypeScript, the keyof keyword serves as a robust mechanism to derive a union of all the property names (keys) from a specified type.
It effectively pulls the keys from an object type and presents them as a string literal union type. This functionality allows for the creation of more type-safe and adaptable code by limiting values to the legitimate keys of a type,
thereby avoiding errors such as trying to access properties that do not exist. For instance, take the interface User as an example:

For instance, take the interface User as an example:
interface User {
  id: number;
  name: string;
  email: string;
}
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: "Alice", email: "alice@example.com" };

const userName = getProperty(user, "name");  
const userAge = getProperty(user, "age");    
