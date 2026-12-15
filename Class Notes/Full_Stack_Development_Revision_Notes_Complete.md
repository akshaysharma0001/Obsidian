# MCAE 0004 - Full Stack Development
## Exam-Ready Revision Notes

**Course:** Full Stack Development  
**Credits:** 3  |  **L-T-P:** 3-0-0  
**Organisation:** Exact syllabus order - Module I, then Module II

> **Source and expansion note:** The uploaded syllabus, assignments and study notes remain the foundation and determine the order and terminology. The sections previously marked as gaps have now been completed using official product/library documentation and standard explanations. These additions are labelled **Supplementary completion** in the relevant sections. Technical platform settings can change; use the linked official documentation when implementing a live project.

---

## How to revise from these notes

- Learn the **bold definitions** and compare the tables.
- Practise writing the short code patterns without looking.
- Trace each flowchart aloud from beginning to end.
- Attempt the recall questions before checking the answer key.
- Treat **Supplementary completion** paragraphs as explanations added to close gaps in the supplied notes; the uploaded notes themselves remain the basis for the other sections.

## Checklist for the requested end-term topics

| Your requested item | Where it is covered in this document |
|---|---|
| HTTP, File System and Path modules | **Topic 5.2-5.4** |
| Routes, controllers, models, middleware and configuration | **Topic 5.6-5.9** and the complete file-by-file project in **Topic 6.9** |
| Database connectivity | **Topic 6.4** and **Topic 6.9** (`config/db.js`, `.env`, `server.js`) |
| Authentication and authorization | **Topic 7**, including the frontend/backend sequence in **Topic 7.6** |
| JWT token | **Topic 7.3** and **Topic 7.6** |
| Client-server architecture | **Topic 1.2** |
| Basic frontend and backend definitions | **Topic 1.1-1.2** |
| Complete MongoDB PDF material | **Topic 6.1-6.8**, plus the integrated project in **Topic 6.9** |
| Complete JavaScript notes from all three handwritten PDFs | **Appendix A**; the ES6/Promises syllabus material remains in **Topic 2** |

The following project section is deliberately shown **file by file**. Learn both the definition of each layer and the direction in which a request moves through it.

---

# MODULE I

# 1. Introduction to Full Stack Development

## 1.1 Overview of Full Stack Architecture

- A **full stack application** contains a **client side (frontend)** and a **server side (backend)**.
- The frontend presents the interface: buttons, forms, menus, images, tables, cards and other visible elements.
- The backend processes operations such as login, registration, saving data, searching, placing orders, updating profiles and deleting records.
- The backend communicates with the database.

**Basic architecture**

```text
User
  -> Frontend / Client
  -> Backend / Server
  -> Database
  -> Backend / Server
  -> Frontend / Client
  -> User sees the response
```

**Example from the study notes:** A student management system may show student name, email and roll number on the frontend. The backend handles the operations and communicates with the database where the student data is stored.

## 1.2 Client-Server Architecture

- **Client:** The side that initiates a request, such as a browser or frontend application.
- **Server:** Receives the request, performs the required processing and sends a response.
- A request may contain an HTTP **method**, **URL**, **headers** and **body**.
- A response returns information to the client; the Node/Express notes show JSON responses.

**Request-response sequence**

```text
Client action
    -> HTTP request
    -> Server receives request
    -> Server processes the request
    -> Database operation, when required
    -> Server prepares response
    -> HTTP response
    -> Client displays result
```

**Example: login flow shown in the backend notes**

```text
POST /api/login
    -> Receive request
    -> Validate data
    -> Find user
    -> Check password
    -> Generate token
    -> Send response
```

The uploaded notes show this as a high-level process. Topic 7 expands it into password verification, token issuance, authentication middleware and authorization checks.

## 1.3 MERN Stack Overview

**MERN** combines four technologies:

| Part | Role supported by the uploaded notes |
|---|---|
| **MongoDB** | NoSQL database; stores data in collections containing documents. |
| **Express.js** | Web framework built on Node.js; used to create web servers, routes, middleware and APIs. |
| **React** | JavaScript library used to build interactive user interfaces with reusable components. |
| **Node.js** | JavaScript runtime environment that allows JavaScript to run outside the browser, including on the server. |

**MERN request path**

```text
React (frontend / UI)
    -> Express.js (routes and request handling)
    -> Node.js (server-side JavaScript runtime)
    -> MongoDB (database)
    -> Response returns to React
```

**Important distinction:** React is the part mainly responsible for the **user interface**. Node.js is not a programming language; it is a runtime environment. Express.js is a framework built on Node.js.

## 1.4 Development Environment Setup

| Tool | Purpose in the development environment |
|---|---|
| **VS Code** | A source-code editor used to create and edit project files. It provides syntax highlighting, code completion (IntelliSense), navigation, integrated terminal, debugging and Git/source-control support. It is an editor, not the JavaScript runtime. |
| **Node.js** | Runs JavaScript outside the browser, including server-side code. Check installation with `node --version` or `node -v`. |
| **npm** | Node Package Manager: installs packages, manages dependencies, runs project scripts and publishes packages. |
| **Git** | A version-control system that records project changes so they can be reviewed, compared and restored. It supports local commits and collaboration through remote repositories. |

**Useful setup commands shown in the Node.js notes**

```bash
node --version
npm --version
npm init -y
npm install express
node app.js
```

- `npm init -y` creates a `package.json` file.
- `package.json` stores project information and scripts.
- `npm install express` downloads Express, creates/updates `node_modules`, adds Express to `package.json` and updates `package-lock.json`.
- `node_modules` contains installed packages and their dependencies. The notes say not to commit this folder to Git.
- `package-lock.json` records the dependency tree and resolved package versions; the notes say it should generally be committed.

**Suggested VS Code workflow**

1. Open the project folder in VS Code (`File -> Open Folder`).
2. Use the Explorer panel to open files such as `app.js`, `package.json` or `src/App.jsx`.
3. Open the integrated terminal and run Node/npm commands in the project folder.
4. Use IntelliSense, syntax highlighting and the debugger while writing and testing code.
5. Use the Source Control panel or terminal commands to inspect and commit Git changes.

**Git terms to remember**

- **Repository:** the project whose change history Git tracks.
- **Working tree:** the current files being edited.
- **Stage:** select changes for the next commit (`git add`).
- **Commit:** save a local snapshot with a message (`git commit`).
- **Remote:** a copy of the repository hosted elsewhere, such as a Git hosting service.
- **Push:** send local commits to the remote (`git push`).

**Git command sequence shown in the notes**

```bash
git init
git status
git add .
git commit -m "feat: create student API"
git push
```

**Common exam traps**

- Do not call **Node.js** a programming language.
- Do not call **Express.js** a database; it is a Node.js framework.
- Do not confuse the **frontend** with the backend.
- Do not say that **React** stores the application's persistent database records; MongoDB is the database in the MERN stack.
- Do not confuse `npm` with Node.js: npm manages packages; Node.js runs JavaScript.
- VS Code is the editor; Node.js is the runtime; npm is the package manager; Git tracks versions of the project.
- `git add` stages changes; `git commit` saves a local snapshot; `git push` sends commits to a remote repository.

**Quick memory aid:** **E-N-P-G** = **E**ditor (VS Code), **N**ode runtime, **P**ackage manager (npm), **G**it version control. For MERN: **M-E-R-N** = MongoDB (data), Express (API framework), React (UI), Node (JavaScript runtime).

### Active Recall - Topic 1

1. **Short answer:** What are the frontend and backend responsibilities in a full stack application?
2. **Conceptual:** Trace what happens when a client requests student records from a server.
3. **Short answer:** Expand MERN and identify the UI technology.
4. **Conceptual:** Distinguish Node.js, Express.js and npm.

**Answer key**

1. Frontend presents the interface; backend processes requests and communicates with the database.
2. Client sends an HTTP request -> server processes it -> database is accessed if required -> server returns a response -> client displays the result.
3. MongoDB, Express.js, React and Node.js; React is responsible for the user interface.
4. Node.js is a JavaScript runtime; Express.js is a web framework on Node.js; npm manages packages, dependencies and scripts.

---

# 2. Modern JavaScript (ES6)

## 2.1 `let` and `const`

- **`let`** declares a variable whose value can be reassigned.
- **`const`** declares a binding that cannot be reassigned.
- The uploaded handwritten notes explicitly show that a `const` object can still have one of its properties changed. `const` does not make the object's properties automatically immutable.

```javascript
let age = 28;
age = 25;                 // allowed

const country = "India";
// country = "USA";       // reassignment is not allowed

const student = { name: "Ram" };
student.name = "Sachin";  // property update shown in the notes
```

| Point | `let` | `const` |
|---|---|---|
| Reassign variable | Yes | No |
| Example | `let age = 20; age = 21;` | `const city = "Agra";` |
| Object property update | Not restricted by the declaration itself | The notes show a property can be updated even though the binding cannot be reassigned. |

**Common exam trap:** `const` prevents reassignment of the variable binding; do not claim that it freezes every property of an object.

**Quick memory aid:** **let = later reassignment allowed; const = constant binding.**

## 2.2 Arrow Functions

- An **arrow function** is a shorter function syntax.
- The notes show both a block-body form with an explicit `return` and a short expression-body form with an implicit return.

```javascript
// Block body: explicit return
const add = (a, b) => {
  return a + b;
};

// Expression body: implicit return
const addShort = (a, b) => a + b;

// One parameter
const square = n => n * n;
```

**Rule to remember**

- With `{ }` as the function body, write `return` when a value must be returned.
- With a single expression and no block braces, the expression is returned implicitly.

**Common exam trap:** This block does not return the product:

```javascript
const multiply = (a, b) => {
  a * b;                 // no return
};
```

Correct versions:

```javascript
const multiply1 = (a, b) => a * b;

const multiply2 = (a, b) => {
  return a * b;
};
```

## 2.3 Template Literals

- **Template literals** use backticks (`` ` ``) instead of ordinary quote marks.
- `${...}` inserts a variable or expression into the string.
- The handwritten notes show variables such as `name` and `age` inserted into a sentence.

```javascript
const firstName = "Ravi";
const lastName = "Sharma";

const fullName = `${firstName} ${lastName}`;
console.log(fullName);
```

**Common exam trap:** Use backticks for interpolation. A normal quoted string does not perform `${...}` interpolation.

**Quick memory aid:** **Backticks + `${expression}` = value inside text.**

## 2.4 Destructuring

- **Destructuring** is shorthand syntax for unpacking values from an array or properties from an object into separate variables.
- Object destructuring uses property names.
- Array destructuring uses position/order.
- The notes also show renaming a property during destructuring and providing a default value.

```javascript
const student = {
  name: "Sachin",
  age: 20,
  city: "Agra"
};

const { name, age } = student;

// Rename while extracting
const { name: studentName } = student;

// Default value
const { course = "Unknown" } = student;

// Array destructuring
const numbers = [10, 20, 30];
const [first, second, third] = numbers;
```

**Common exam trap:** Object destructuring matches property names; array destructuring follows positions.

## 2.5 Spread and Rest Operators

Both use three dots (`...`), but their purposes are different.

| Operator use | Purpose | Example |
|---|---|---|
| **Spread** | Expands values from an array or object into another array/object or argument list. | `const copy = [...numbers, 40];` |
| **Rest** | Collects multiple arguments into one array parameter. | `function add(...numbers) {}` |

**Array spread**

```javascript
const numbers = [10, 20, 30];
const result = [...numbers, 40];
// [10, 20, 30, 40]
```

**Object spread**

```javascript
const student = { name: "Rahul", age: 21 };
const updatedStudent = {
  ...student,
  city: "Agra"
};
```

**Rest parameter**

```javascript
function add(...numbers) {
  return numbers.reduce((sum, number) => sum + number, 0);
}

console.log(add(10, 20, 30, 40));
```

**Rule:** In a function parameter list, rest collects the supplied arguments into an array. In an array/object expression, spread expands values.

**Common exam traps**

- `[numbers, 40]` creates a nested array; `[...numbers, 40]` places the original array values into the new array.
- `function total(values)` accepts one parameter; `function total(...values)` collects any number of arguments.
- Do not describe spread as a variable-unpacking operation. That is the role of destructuring.

**Quick memory aid:** **Spread spreads out; rest receives and gathers.**

## 2.6 Modules

- **Modules** divide a project into separate files so that related functionality can be organised and reused.
- The Node.js notes describe modular programming as a way to avoid placing an entire growing backend in one file.
- The JavaScript notes show **named exports** and **default exports**.

**Named export** - more than one named item can be exported from a file.

```javascript
// math.js
export const pi = 3.14;

export function add(a, b) {
  return a + b;
}

// main.js
import { pi, add } from "./math.js";
```

**Default export** - the notes describe it as suitable when a file has one main item; only one default export is shown per file.

```javascript
// greet.js
export default function greet(name) {
  return `Hello ${name}`;
}

// app.js
import greet from "./greet.js";
```

**Comparison**

| Named export | Default export |
|---|---|
| Imported with the exported name in braces. | Imported without braces in the example shown. |
| Can export multiple named items. | Notes describe one default export per file. |

**Common exam trap:** If a file imports `{ add }`, the source file must export a named item called `add`.

## 2.7 Promises

- A **Promise** is an object representing the eventual result of an asynchronous operation.
- A Promise begins in **pending** and eventually becomes either **fulfilled** or **rejected**.

| State | Meaning |
|---|---|
| **Pending** | Operation is still running. |
| **Fulfilled** | Operation completed successfully. |
| **Rejected** | Operation failed. |

**Promise state diagram**

```text
             Promise
                |
             Pending
              /   \
             /     \
            v       v
       Fulfilled  Rejected
        success    failure
```

**Creating and consuming a Promise**

```javascript
const promise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Task completed");
  } else {
    reject("Task failed");
  }
});

promise
  .then(result => console.log(result))
  .catch(error => console.log(error));
```

- `resolve()` is used for success.
- `reject()` is used for failure.
- `.then()` handles a fulfilled result in the examples.
- `.catch()` handles an error/rejection in the examples.
- **Promise chaining** connects dependent asynchronous operations; return the next Promise so the following `.then()` receives its result.
- `Promise.all([...])` is shown for independent operations that can run concurrently; the result array follows the order of the supplied Promises.

**Callback vs Promise vs async/await**

| Method | Main idea | Error handling shown in notes |
|---|---|---|
| Callback | Pass a function to be called later. Nested callbacks can become difficult to manage. | Callback-based |
| Promise | Represents a future result and supports chaining. | `.catch()` |
| async/await | Promise-based syntax that often reads more clearly. | `try...catch` |

**Common exam traps:** A Promise has three states, but only two possible final states: fulfilled or rejected. `pending` is the starting state.

## 2.8 Async/Await

- **`async`** marks an asynchronous function. The notes state that an async function always returns a Promise.
- **`await`** waits for a Promise result before continuing the current async function.
- `await` does not make the whole application synchronous. The notes explain that it waits inside the async function while other application code can continue.
- Use `try...catch` to handle errors in an async function.

```javascript
async function getData() {
  try {
    const result = await somePromise;
    console.log(result);
  } catch (error) {
    console.log("Error:", error);
  }
}
```

**Async function returns a Promise**

```javascript
async function greet() {
  return "Hello";
}

// greet() returns a Promise, not a direct string.
```

**Important caller-side rule**

```javascript
async function getUser() {
  const result = await getData();
  return result;              // return data to the caller
}

async function main() {
  const user = await getUser();
  console.log(user.name);
}
```

The uploaded assignment specifically tests the mistake of calling `getUser()` and immediately reading `user.name` as though the async function returned a normal object. The function must return the data, and the caller must handle the Promise.

**Quick memory aid:** **async creates a Promise; await obtains its settled result inside async code.**

**Common exam traps**

- An async function always returns a Promise.
- `await` belongs inside an async function in the examples taught.
- Use `return` when the caller needs the resulting data.
- In Promise chains, return the next Promise to connect the chain.

### Active Recall - Topic 2

1. **Short answer:** What is the reassignment difference between `let` and `const`?
2. **Code concept:** Why does an arrow function with a block body need `return` to produce a value?
3. **Short answer:** How are destructuring and spread different?
4. **Conceptual:** Name the three Promise states and explain what `await` does.

**Answer key**

1. A `let` variable can be reassigned; a `const` binding cannot be reassigned.
2. A block body does not implicitly return its last expression; write `return` explicitly.
3. Destructuring extracts values/properties into variables; spread expands values into another array/object or argument list.
4. Pending, fulfilled and rejected. `await` waits for a Promise result before continuing the current async function.

---

# 3. Frontend Development using React

## 3.1 React Architecture

- **React** is a JavaScript library used to build interactive user interfaces.
- A React application is divided into small, reusable **components**.
- Each component has a responsibility. Example: `Navbar` handles navigation, `ProductList` displays products, `ProductCard` displays one product, and `Footer` displays footer information.
- React generally follows **one-way data flow**: parent component -> props -> child component.

**Component tree example**

```text
App
 |
 +-- Navbar
 +-- Sidebar
 +-- ProductList
 |     +-- ProductCard
 |     +-- ProductCard
 |     +-- ProductCard
 +-- Footer
```

**Why component-based UI?**

- Components can be reused.
- Each component has a defined responsibility.
- UI management is easier when a large interface is divided into smaller parts.
- The React notes also identify state management, efficient updates and suitability for Single Page Applications as React benefits.

## 3.2 JSX

- **JSX** stands for **JavaScript XML**.
- It allows HTML-like syntax to be written inside JavaScript.
- Use `{ }` to place JavaScript expressions inside JSX.

```jsx
function App() {
  const name = "Sachin";
  const age = 25;

  return (
    <div>
      <h1>Hello {name}</h1>
      <p>Age: {age}</p>
    </div>
  );
}
```

**JSX rules shown in the React notes**

- Return one parent element around sibling elements.
- Place JavaScript expressions inside `{ }`.

**Common exam trap:** JSX looks like HTML, but it is written inside JavaScript. Do not omit the parent wrapper when returning multiple sibling elements.

## 3.3 Functional Components

- A **functional component** is a JavaScript function used to define a part of the React UI.
- It returns JSX.

```jsx
function Student() {
  return <h2>Student Details</h2>;
}
```

- A component can be composed inside another component.

```jsx
function App() {
  return <Student />;
}
```

## 3.4 Props

- **Props** are data passed from a parent component to a child component.
- Props are **read-only** for the receiving child.
- A component can access props through `props.name` or by destructuring the props object.

```jsx
function Student({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age}</p>
    </div>
  );
}

function App() {
  return <Student name="Rahul" age={22} />;
}
```

## 3.5 State

- **State** is data that can change during the lifetime of a component.
- The React notes show `useState()` for managing state.
- Update state using the setter function, not by directly assigning to the state variable.

```jsx
const [count, setCount] = useState(0);

// Correct update
setCount(count + 1);

// When new value depends on previous value
setCount(prev => prev + 1);
```

**Props vs State**

| Props | State |
|---|---|
| Passed from parent to child. | Managed by the component. |
| Read-only to the receiving component. | Can be updated using its setter. |
| Used to pass data. | Represents data that changes. |
| Example: `name`. | Example: `count`. |

**Common exam trap:** Do not update a React state variable directly, and do not modify props inside the child component.

## 3.6 Event Handling

- React event names use **camelCase**: `onClick`, `onChange`, `onSubmit`, `onMouseEnter`, `onKeyDown`.
- Pass a function reference as the event handler.
- Use an arrow function when arguments must be passed to the handler.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(prev => prev + 1)}>
      Count: {count}
    </button>
  );
}
```

**Common exam trap**

```jsx
// Wrong: calls the function during rendering
<button onClick={setCount(count + 1)}>Count</button>

// Correct: passes a function to run on click
<button onClick={() => setCount(count + 1)}>Count</button>
```

## 3.7 Conditional Rendering

**Conditional rendering** means displaying UI according to a condition.

Three patterns shown in the notes:

```jsx
// 1. if/else
if (isLoggedIn) {
  return <h1>Welcome User</h1>;
}
return <h1>Please Login</h1>;

// 2. Ternary
{isLoggedIn ? <button>Logout</button> : <button>Login</button>}

// 3. Logical AND
{isAdmin && <button>Admin Panel</button>}
```

**Rule:** Use a ternary when choosing between two outputs; use `&&` when content should appear only when the condition is true.

## 3.8 Lists and Keys

- The notes show `map()` to display an array as a list of JSX elements.
- Each list item should have a **unique and stable key**.
- The key helps React identify which item was added, removed or changed.
- Prefer an item ID, such as `student.id`; avoid an array index when the list can change order.

```jsx
const students = [
  { id: 1, name: "Rahul" },
  { id: 2, name: "Aman" }
];

function Students() {
  return (
    <ul>
      {students.map(student => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}
```

**Common exam trap:** Displaying the correct list does not remove the need for keys. Keys identify the list item; they are not ordinary text shown to the user.

## 3.9 Forms

- Forms are used for inputs such as login, registration, search, add-product, add-student and contact forms.
- The React notes demonstrate **controlled components**: the input's value comes from React state.
- `onChange` updates state as the user types.
- `onSubmit` handles form submission.
- `e.preventDefault()` prevents the browser's default form submission behaviour shown in the notes.

```jsx
function Form() {
  const [name, setName] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    console.log(name);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Controlled-input flow**

```text
User types
  -> onChange
  -> setter function
  -> React state changes
  -> input displays updated state
```

**Common exam trap:** An input with `value={name}` but no working `onChange` handler cannot update the state from user typing.

## 3.10 React Hooks: `useState` and `useEffect`

- **Hooks** allow functional components to use React features.
- `useState` manages state.
- `useEffect` performs side effects such as API calls, timers, event listeners, subscriptions and interaction with external systems.

**`useState` syntax**

```jsx
const [state, setState] = useState(initialValue);
```

**`useEffect` dependency patterns shown in the notes**

| Form | Behaviour described in the notes |
|---|---|
| `useEffect(() => { ... });` | Runs after every render. |
| `useEffect(() => { ... }, []);` | Runs once after the initial mount; commonly used for initial API calls. |
| `useEffect(() => { ... }, [count]);` | Runs when `count` changes. |

**Cleanup example**

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Running");
  }, 1000);

  return () => clearInterval(timer);
}, []);
```

The returned function is used for cleanup when the effect is removed/cleaned up.

## 3.11 Component Lifecycle

The React notes describe three stages:

```text
Mounting
   -> Updating
   -> Unmounting
```

- **Mounting:** Component is created and added to the UI.
- **Updating:** Component re-renders because props or state change.
- **Unmounting:** Component is removed from the UI.
- `useEffect` dependency patterns and its returned cleanup function support lifecycle-related work in functional components.

**Quick memory aid:** **M-U-U** = Mounting -> Updating -> Unmounting.

## 3.12 React Router for Single Page Applications

- **React Router** is used to navigate between different views/pages in a React application.
- The notes use `BrowserRouter`, `Routes` and `Route` to define paths.
- Use `Link` for internal navigation without a full page reload.
- Dynamic routes can use a route parameter such as `:id`; `useParams()` reads it.

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link
} from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/products/:id" element={<ProductDetails />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Common exam trap:** The notes distinguish React Router's `<Link>` from a normal `<a>` tag: `<Link>` supports client-side navigation without a full page reload.

### Active Recall - Topic 3

1. **Short answer:** What is a React component, and why is a component-based interface useful?
2. **Comparison:** Distinguish props and state.
3. **Code concept:** Why should an event handler be written as `onClick={() => setCount(count + 1)}` rather than calling `setCount(...)` directly in the JSX prop?
4. **Conceptual:** What do `useState`, `useEffect` and React Router do?

**Answer key**

1. A component is a reusable UI unit; splitting a large interface into responsible units makes it easier to manage and reuse.
2. Props are passed from parent to child and are read-only; state is managed by a component and updated with its setter.
3. The arrow function defers the state update until the click; direct invocation runs during rendering.
4. `useState` manages component state; `useEffect` performs side effects; React Router navigates between views/routes in an SPA.

---

# 4. API Integration

## 4.1 Fetch API

- The asynchronous programming notes state that **`fetch()` makes HTTP requests** and returns a Promise.
- The result is handled asynchronously using `.then()` or `async/await`.

**Promise style**

```javascript
fetch("/api/students")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.log(error));
```

**async/await style**

```javascript
async function getStudents() {
  try {
    const response = await fetch("/api/students");

    if (!response.ok) {
      throw new Error("Failed to fetch students");
    }

    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.log(error);
  }
}
```

## 4.2 Axios

**Axios** is a Promise-based HTTP client used in browser applications and Node.js to send HTTP requests and receive responses. It is an alternative to the browser Fetch API.

**Install**

```bash
npm install axios
```

**GET request in a React component**

```jsx
import { useEffect, useState } from "react";
import axios from "axios";

function Students() {
  const [students, setStudents] = useState([]);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadStudents() {
      try {
        const response = await axios.get("/api/students");
        setStudents(response.data);
      } catch (err) {
        setError(err.response?.data?.message || err.message);
      }
    }
    loadStudents();
  }, []);

  if (error) return <p>{error}</p>;
  return <ul>{students.map(s => <li key={s._id}>{s.name}</li>)}</ul>;
}
```

**Common request methods**

```javascript
const listResponse = await axios.get("/api/students");
const oneResponse = await axios.get("/api/students/10");
const createResponse = await axios.post("/api/students", {
  name: "Ravi",
  course: "MCA"
});
const updateResponse = await axios.put("/api/students/10", {
  name: "Ravi Kumar",
  course: "MCA"
});
await axios.delete("/api/students/10");
```

- The actual response body is available through **`response.data`**.
- The response also contains metadata such as status and headers.
- Requests return Promises, so use `.then().catch()` or `async/await` with `try...catch`.
- Axios rejects the Promise by default for responses outside its configured success-status range; the error can contain `error.response` when the server sent a response.
- Set a timeout for requests that should not remain pending indefinitely.

**Fetch API vs Axios**

| Point | Fetch API | Axios |
|---|---|---|
| Availability | Built into modern browsers. | Installed as a package. |
| Result | Returns a `Response`; call `response.json()` to parse JSON. | Parsed response body is normally available as `response.data`. |
| HTTP error status | Check `response.ok` yourself; a `404` response does not by itself reject the Fetch Promise. | Non-success HTTP status normally rejects the Promise. |
| Request | `fetch(url, options)` | `axios.get(url)`, `axios.post(url, data)` etc. |

**Common exam traps**

- Do not write `response.json()` when reading an Axios response; use `response.data`.
- Axios is not a database and does not replace Express; it sends requests to an API.
- Both Fetch and Axios support asynchronous request handling through Promises.

**Quick memory aid:** **Fetch = parse with `.json()`; Axios = read `.data`.**

**Supplementary completion:** Axios behaviour and examples are added from the official Axios getting-started/API documentation. [Axios documentation](https://axios-http.com/docs/intro).

## 4.3 Handling JSON Data

- **JSON** means **JavaScript Object Notation**.
- The Node.js notes describe JSON as a common format for exchanging data between the frontend and backend.
- Express can send JSON with `res.json(...)`.
- With Fetch, the response body is converted using `response.json()`.
- In the React API example, the code checks `response.ok`, parses the JSON, stores it in state and renders the result.

**Important two-step process**

```text
fetch(url)
   -> HTTP Response
   -> response.json()
   -> JavaScript data
```

**Common exam trap:** `response.json` is a function reference; call it as `response.json()` to parse the response body.

## 4.4 Component-Based UI Design and Best Practices

- Divide the interface into reusable components with clear responsibilities.
- Pass data from parent to child using props.
- Use state for values that change in a component.
- Use `useEffect` for the API call in the React example.
- Represent loading and error conditions separately.
- Use `map()` to render the returned list and give each item a key.

**API-to-UI flow shown by combining the React API example and backend API pattern**

```text
React component
   -> fetch("/api/students")
   -> Express route receives request
   -> Backend processes request
   -> Server returns JSON
   -> response.json()
   -> setState(data)
   -> React renders the list
```

**Example: loading, error and data states**

```text
Start request
   -> loading = true
   -> fetch and parse JSON
       -> success: store data
       -> failure: store error
   -> loading = false
   -> render data or error message
```

**Additional API/UI best practices**

- Keep each component focused on a clear UI responsibility; move reusable request code into a small API/service module when several components use it.
- Show a **loading state** while waiting, a useful **error message** on failure and a clear **empty state** when the result list contains no records.
- Check the HTTP outcome. With Fetch, inspect `response.ok`; with Axios, handle rejected responses and inspect `error.response` where present.
- Parse or use the response body before reading its fields: Fetch uses `await response.json()`; Axios uses `response.data`.
- Use stable keys when rendering lists. Do not use the array index as a key when items can be inserted, deleted or reordered.
- Keep API base URLs configurable by environment. Never place database passwords, JWT signing secrets or other private server credentials in frontend code or public frontend environment variables.
- When frontend and backend run on different origins, configure the backend's CORS policy to allow the intended frontend origin. CORS is not an authentication mechanism.
- Avoid duplicating the same network-call logic across multiple components; centralising it makes error handling and endpoint changes easier to maintain.

**API-to-UI flow shown by the notes and completed examples**

### Active Recall - Topic 4

1. **Short answer:** What does `fetch()` return, and what is the purpose of `response.json()`?
2. **Code concept:** What is wrong with `.then(response => response.json)`?
3. **Conceptual:** Name the loading, success and failure steps in the React API example.
4. **Short answer:** Is Axios explained in the uploaded study notes?

**Answer key**

1. `fetch()` returns a Promise; `response.json()` parses the response body into JavaScript data.
2. It references the function without calling it; use `response.json()`.
3. Set loading true -> fetch -> check/parse response -> store data or error -> set loading false -> render the relevant UI.
4. Axios is a Promise-based HTTP client; its response body is accessed through `response.data`.

---

# MODULE II

# 5. Backend Development using Node.js & Express

## 5.1 Introduction to Node.js

- **Node.js** is a JavaScript runtime environment that allows JavaScript to run outside the browser, including on a server.
- It is **not a programming language**; JavaScript is the programming language.
- The notes describe Node.js as using an **event-driven, non-blocking architecture** and identify API requests, database operations, file operations and network operations as suitable I/O use cases.

**JavaScript execution environments**

```text
Browser JavaScript -> Browser environment
Server-side JavaScript -> Node.js -> Server
```

## 5.2 File System Module (`fs`)

- Node.js provides the built-in **File System (`fs`) module** for file and directory operations.
- The notes demonstrate creating, reading, replacing, appending and deleting files, creating directories and checking whether a file exists.

| Method | Purpose shown in the notes |
|---|---|
| `fs.writeFileSync()` | Create a file or replace its contents. |
| `fs.readFileSync()` | Read file contents synchronously. |
| `fs.appendFileSync()` | Append content without replacing existing content. |
| `fs.unlinkSync()` | Delete a file. |
| `fs.mkdirSync()` | Create a directory. |
| `fs.existsSync()` | Check whether a file exists. |
| `fs.readFile()` | Read a file asynchronously using a callback. |

**Synchronous vs asynchronous file reading**

```javascript
const fs = require("fs");

// Synchronous: blocks while the operation completes
const data = fs.readFileSync("message.txt", "utf-8");

// Asynchronous: callback runs after the operation completes
fs.readFile("message.txt", "utf-8", (err, data) => {
  if (err) {
    console.log(err);
    return;
  }
  console.log(data);
});
```

**Important rule:** The notes caution against synchronous file operations in request handlers because they block execution; asynchronous I/O is generally preferred for server applications.

## 5.3 HTTP Module

- **HTTP** stands for **HyperText Transfer Protocol**.
- It is the protocol commonly used for communication between clients and servers.
- A request can contain a method, URL, headers and body.
- The server sends an HTTP response.
- Node.js provides a built-in `http` module to create a server.

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Hello from Node.js server");
});

server.listen(3000);
```

**Flow**

```text
Browser / Client
   -> HTTP Request
   -> Node HTTP Server
   -> HTTP Response
   -> Browser / Client
```

## 5.4 Path Module

- File paths may differ between operating systems.
- Node.js provides the **`path` module** to construct and examine paths.

| Method/property | Purpose shown in the notes |
|---|---|
| `path.join(...)` | Joins path parts using the correct operating-system separator. |
| `path.basename(path)` | Returns the final file name, e.g. `profile.jpg`. |
| `path.dirname(path)` | Returns the directory part, e.g. `/uploads`. |
| `path.extname(path)` | Returns the extension, e.g. `.jpg`. |
| `__dirname` | In the CommonJS example, gives the directory of the current file. |

```javascript
const path = require("path");

const filePath = path.join(__dirname, "data", "users.json");
console.log(path.basename(filePath));
console.log(path.extname(filePath));
```

## 5.5 Express Framework

- **Express.js** is a lightweight web framework built for Node.js.
- The notes show it being used to create web servers, APIs, routes, middleware and request handling.
- Install it with `npm install express`.

```javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Welcome to my server");
});

app.listen(3000);
```

## 5.6 Project Structure

The backend notes show this example structure for a growing Express application:

```text
server/
|
+-- config/
+-- controllers/
+-- middleware/
+-- models/
+-- routes/
+-- services/
+-- utils/
+-- validators/
+-- .env
+-- .gitignore
+-- app.js
+-- server.js
+-- package.json
+-- package-lock.json
```

**Meaning and responsibility of each project layer**

| Folder/file | Responsibility | Exam wording |
|---|---|---|
| `config/` | Holds configuration code such as the MongoDB connection function. | Application configuration / database setup. |
| `routes/` | Maps an HTTP method and URL to middleware and a controller function. | Decides which handler receives a request. |
| `controllers/` | Reads request data, calls the model/business logic and sends the response. | Handles request and response logic. |
| `models/` | Defines Mongoose schemas and models used to read/write database documents. | Represents the data structure and database operations. |
| `middleware/` | Runs between request arrival and the final response; can log, authenticate, validate or handle errors. | Common request-processing functions. |
| `services/` | Can hold reusable application/business operations shared by controllers. | Separates business logic when a project needs it. |
| `validators/` | Can hold input-validation rules. | Checks request data before processing. |
| `utils/` | Holds small reusable helper functions. | Common utility code. |
| `.env` | Stores environment-specific values and secrets outside source code. | Configuration values / secrets. |
| `app.js` | Creates and configures the Express app and registers middleware/routes/errors. | Application setup. |
| `server.js` | Connects required services and starts listening on a port. | Server startup. |

**One-request path through the files**

```text
Client request
  -> app.js middleware
  -> routes/studentRoutes.js
  -> controllers/studentController.js
  -> models/Student.js
  -> MongoDB
  -> controller prepares response
  -> Express sends JSON response
```

**Important distinction:** A route selects the handler; a controller performs request/response work; a model communicates with the database using a schema; middleware performs shared work in the request-response cycle; configuration supplies connection/settings values.

- **`app.js`** configures Express: middleware, routes and error handling.
- **`server.js`** starts the server using `app.listen(...)` in the example.
- The notes say this separation helps testing and cleaner architecture; a small beginner project may keep everything in `app.js`.

## 5.7 Routing

- **Routing** determines what should happen for a particular URL and HTTP method.
- Express route parameters identify a resource; query parameters are commonly used for search, filtering, sorting and pagination.

**HTTP methods used in REST APIs**

| Method | Purpose shown in the notes | Example |
|---|---|---|
| `GET` | Retrieve data. | `GET /students` |
| `POST` | Create data. | `POST /students` |
| `PUT` | Usually replace/update an entire resource. | `PUT /students/101` |
| `PATCH` | Partially update a resource. | `PATCH /students/101` |
| `DELETE` | Delete a resource. | `DELETE /students/101` |

**Route parameter vs query parameter**

| Route parameter | Query parameter |
|---|---|
| Example: `/students/101` | Example: `/students?course=MCA` |
| Read with `req.params.id` | Read with `req.query.course` |
| Identifies a particular resource. | Commonly used for search/filtering/sorting/pagination. |

## 5.8 Middleware

- **Middleware** is a function that executes during the request-response cycle.
- The notes list logging requests, authentication, validation, JSON parsing, permission checks and error handling as middleware uses.
- `next()` tells Express that the middleware has finished and processing can continue.
- If middleware neither sends a response nor calls `next()`, the request can remain hanging.
- Middleware such as `express.json()` should be registered before routes that need the parsed JSON body.

```javascript
app.use((req, res, next) => {
  console.log("Request received");
  next();
});

app.use(express.json());
```

**Middleware flow**

```text
Client Request
   -> Middleware 1
   -> Middleware 2
   -> Route Handler
   -> Response
```

## 5.9 RESTful API Development

- The notes demonstrate a **REST API** for a Student Management System.
- Each endpoint is planned by identifying the HTTP method, URL and purpose before implementation.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/students` | Get all students. |
| `GET` | `/api/students/:id` | Get one student. |
| `POST` | `/api/students` | Create a student. |
| `PUT` | `/api/students/:id` | Update a student. |
| `DELETE` | `/api/students/:id` | Delete a student. |

**Request-processing flow from the backend notes**

```text
React
  -> HTTP Request
  -> Express Server
  -> Middleware
  -> Router
  -> Controller
  -> Validation
  -> Business Logic
  -> Database
  -> Controller
  -> HTTP Response
  -> React
```

## 5.10 Postman

- **Postman** is a tool for testing APIs.
- It allows the backend endpoint to be tested before the frontend is completed.

**Typical testing workflow**

```text
Create API
   -> Test with Postman
   -> Fix API
   -> Test again
   -> Frontend consumes API
```

- For a `GET` request, choose `GET` and enter the URL.
- For a `POST` request, choose `POST`, then **Body -> raw -> JSON**, and provide the JSON request body.
- The notes also demonstrate `PUT` and `DELETE` endpoint tests.

## 5.11 Error Handling

- Applications can fail because of invalid input, an unavailable database, a missing user, an invalid ID or an unexpected error.
- Use `try...catch` for handling errors in the examples.
- Express error-handling middleware uses four parameters: `(err, req, res, next)`.
- The notes show a 404 handler for an unmatched route and a 500 response for an internal error.

```javascript
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ message: "Internal Server Error" });
});
```

**Common exam trap:** The error handler shown in the notes has four parameters. A normal route handler has `(req, res)` or may use `next` as an additional parameter.

## 5.12 Environment Variables

- **Environment variables** hold values that differ by environment or should not be hard-coded, such as a database password, JWT secret, API key or port.
- The notes show the `dotenv` package.
- Load values with `require("dotenv").config()` and access them through `process.env`.
- Add `.env` to `.gitignore`; do not commit real secrets.

```javascript
require("dotenv").config();

const PORT = process.env.PORT || 3000;
```

**Common exam traps**

- `req.params` is for route parameters; `req.query` is for query parameters.
- `express.json()` must appear before routes that need a parsed JSON body.
- `next()` continues middleware/route processing.
- `404` is shown for a route not found; `500` is shown for an internal server error.
- Keep `.env` and its secrets out of Git; the notes also say not to commit `node_modules`.

**Quick memory aid:** REST method sequence: **G-P-P-P-D** = Get, Post, Put, Patch, Delete.

### Active Recall - Topic 5

1. **Short answer:** What is Node.js, and how is it different from Express.js?
2. **Comparison:** Distinguish `req.params` and `req.query`.
3. **Short answer:** What does middleware do, and what is the purpose of `next()`?
4. **Conceptual:** Why should synchronous file operations generally be avoided in server request handlers?

**Answer key**

1. Node.js is a runtime for JavaScript outside the browser; Express.js is a framework built on Node.js for servers and APIs.
2. `req.params` reads URL route parameters such as `:id`; `req.query` reads query-string values such as `?course=MCA`.
3. Middleware executes during request-response processing; `next()` passes control to the next middleware or route handler.
4. Synchronous file operations block execution while they complete; the notes prefer asynchronous I/O for server applications.

---

# 6. Database using MongoDB

## 6.1 MongoDB Fundamentals

- **MongoDB** is a **NoSQL database** that stores data in documents instead of rows and columns.
- Documents look similar to JSON objects and are stored internally in **BSON** format.
- MongoDB organises data into collections containing documents.

**Example document**

```javascript
{
  name: "Rahul",
  age: 21,
  course: "MCA",
  city: "Agra"
}
```

## 6.2 Database, Collection and Document

| MongoDB term | Meaning | SQL comparison shown in the notes |
|---|---|---|
| **Database** | Stores related collections. | Database |
| **Collection** | Stores related documents. | Table |
| **Document** | Stores one record. | Row |

**Basic shell commands**

```javascript
show dbs
use college
show collections
db.createCollection("students")
```

- `use college` creates/switches to the named database context; the notes state that the database is physically created when data is first stored.

## 6.3 CRUD Operations

**CRUD** = **Create, Read, Update and Delete**.

### Create - insert documents

```javascript
db.students.insertOne({
  name: "Rahul",
  age: 21,
  course: "MCA",
  city: "Agra"
});

// Insert multiple documents
db.students.insertMany([
  { name: "Amit", age: 22, course: "BCA", city: "Delhi" },
  { name: "Priya", age: 20, course: "MCA", city: "Jaipur" }
]);
```

- `insertOne()` inserts one document.
- `insertMany()` inserts multiple documents.

### Read - fetch documents

```javascript
db.students.find();
db.students.find().pretty();
db.students.findOne({ name: "Rahul" });
db.students.find({ city: "Agra" });
```

**Comparison operators**

| Operator | Meaning |
|---|---|
| `$gt` | Greater than |
| `$lt` | Less than |
| `$gte` | Greater than or equal |
| `$lte` | Less than or equal |
| `$ne` | Not equal |
| `$in` | Matches any value in an array |

```javascript
db.students.find({ age: { $gt: 21 } });
db.students.find({ age: { $gte: 21 } });
```

### Update - modify documents

```javascript
// Update one matching document
db.students.updateOne(
  { name: "Rahul" },
  { $set: { city: "Mathura" } }
);

// Increment a numeric field
db.students.updateOne(
  { name: "Amit" },
  { $inc: { age: 1 } }
);

// Update multiple matching documents
db.students.updateMany(
  { course: "MCA" },
  { $set: { department: "Computer Science" } }
);
```

- The first object identifies the document(s) to match.
- `$set` changes the specified field.
- `$inc` increases a numeric value in the shown example.

### Delete - remove documents

```javascript
db.students.deleteOne({ name: "Rahul" });
db.students.deleteMany({ city: "Agra" });
db.students.deleteMany({});
```

**High-risk exam trap:** `deleteMany({})` removes every document in the collection. An empty filter matches all documents in the shown example.

## 6.4 Mongoose ODM

- **Mongoose** is an **Object Data Modeling (ODM)** library used with MongoDB in Node.js applications.
- The notes say it helps define schemas, validate data and interact with MongoDB using JavaScript.

```javascript
const mongoose = require("mongoose");

mongoose.connect("mongodb://127.0.0.1:27017/college")
  .then(() => console.log("MongoDB Connected"))
  .catch(err => console.log(err));
```

## 6.5 Schema Design and Model

- **Schema:** Defines the structure of a document.
- **Model:** Provides methods to interact with a collection using that schema.

```javascript
const studentSchema = new mongoose.Schema({
  name: String,
  age: Number,
  course: String,
  city: String
});

const Student = mongoose.model("Student", studentSchema);
```

- The notes show creating an instance using `new Student({...})` and saving it with `student.save()`.

## 6.6 Validation

- **Validation** means checking whether data is correct before saving it.
- Mongoose schema validation shown in the notes includes:
  - `required`: field must be provided.
  - `min` / `max`: numeric limits.
  - `enum`: only specified values are allowed.

```javascript
const studentSchema = new mongoose.Schema({
  name: { type: String, required: true },
  age: { type: Number, min: 18, max: 30 },
  course: { type: String, enum: ["MCA", "BCA", "B.Tech"] }
});
```

If a document does not satisfy these rules, the notes state that Mongoose validation can reject it when saving.

## 6.7 Relationships and Populate

- Two collections can be connected using **references**.
- In the example, a course document stores the student's ID.
- `ref: "Student"` identifies the model being referenced.
- **`populate()`** retrieves the referenced student's details rather than leaving only the ID in the returned result.

```javascript
const courseSchema = new mongoose.Schema({
  courseName: String,
  student: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "Student"
  }
});

Course.find().populate("student");
```

## 6.8 Aggregate Functions

- **Aggregation** processes documents and calculates results.
- The MongoDB notes demonstrate `$group`, `$sum`, `$avg`, `$match` and `$sort`.

| Stage/operator | Use shown in the notes |
|---|---|
| `$group` | Groups documents. |
| `$sum: 1` | Counts documents in each group in the example. |
| `$avg` | Calculates an average. |
| `$match` | Filters documents. |
| `$sort` | Sorts documents; `1` = ascending, `-1` = descending. |

**Count students by course**

```javascript
db.students.aggregate([
  {
    $group: {
      _id: "$course",
      totalStudents: { $sum: 1 }
    }
  }
]);
```

**Find average age**

```javascript
db.students.aggregate([
  {
    $group: {
      _id: null,
      averageAge: { $avg: "$age" }
    }
  }
]);
```

**Filter and sort**

```javascript
db.students.aggregate([
  { $match: { course: "MCA" } },
  { $sort: { age: 1 } }
]);
```

## 6.9 Practical Project: Express + Mongoose Student API (Theory and Code)

This worked example joins the backend project structure with the MongoDB/Mongoose concepts in the uploaded notes. It uses **CommonJS** (`require` and `module.exports`) to match the Node.js project notes.

### A. Project setup

```bash
mkdir student-management-api
cd student-management-api
npm init -y
npm install express mongoose dotenv cors
```

Add scripts in `package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node server.js"
  }
}
```

### B. Folder structure

```text
student-management-api/
|
+-- config/
|   +-- db.js
+-- controllers/
|   +-- studentController.js
+-- middleware/
|   +-- errorMiddleware.js
+-- models/
|   +-- Student.js
+-- routes/
|   +-- studentRoutes.js
+-- .env
+-- .gitignore
+-- app.js
+-- server.js
+-- package.json
```

### C. Configuration: `.env` and `config/db.js`

`.env` keeps the database connection string and port outside the source code. Do not commit this file.

```dotenv
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/college
```

`.gitignore`:

```text
node_modules/
.env
```

`config/db.js`:

```javascript
const mongoose = require("mongoose");

async function connectDB() {
  if (!process.env.MONGODB_URI) {
    throw new Error("MONGODB_URI is missing from environment variables");
  }

  await mongoose.connect(process.env.MONGODB_URI);
  console.log("MongoDB Connected");
}

module.exports = connectDB;
```

**Explanation**

- `mongoose.connect()` opens the connection to the database named in the URI.
- `await` ensures the startup function waits for the connection attempt to finish.
- `module.exports` makes `connectDB` available to `server.js`.
- The local URI uses `127.0.0.1` and port `27017`; the database name in this example is `college`.
- In a hosted project, set `MONGODB_URI` in the hosting platform's environment settings rather than committing the real connection string.

### D. Model: `models/Student.js`

```javascript
const mongoose = require("mongoose");

const studentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  age: {
    type: Number,
    min: 18,
    max: 30
  },
  course: {
    type: String,
    enum: ["MCA", "BCA", "B.Tech"]
  },
  city: {
    type: String
  }
});

const Student = mongoose.model("Student", studentSchema);
module.exports = Student;
```

**Explanation**

- The **schema** defines the permitted fields, types and validation rules.
- The **model** is created from the schema and supplies methods such as `find()`, `findById()`, `create()` and `findByIdAndUpdate()`.
- The model is exported so the controller can use it.
- `required`, `min`, `max` and `enum` are schema-validation rules demonstrated by the uploaded MongoDB notes.

### E. Controller: `controllers/studentController.js`

The controller calls the model and sends the HTTP response. Errors are passed to the error middleware using `next(error)`.

```javascript
const Student = require("../models/Student");

// READ: get all students
exports.getStudents = async (req, res, next) => {
  try {
    const students = await Student.find();
    res.status(200).json({
      success: true,
      count: students.length,
      data: students
    });
  } catch (error) {
    next(error);
  }
};

// READ: get one student by MongoDB _id
exports.getStudentById = async (req, res, next) => {
  try {
    const student = await Student.findById(req.params.id);
    if (!student) {
      return res.status(404).json({ message: "Student not found" });
    }
    res.status(200).json({ success: true, data: student });
  } catch (error) {
    next(error);
  }
};

// CREATE: insert one student
exports.createStudent = async (req, res, next) => {
  try {
    const student = await Student.create(req.body);
    res.status(201).json({
      success: true,
      message: "Student created successfully",
      data: student
    });
  } catch (error) {
    next(error);
  }
};

// UPDATE: modify a student
exports.updateStudent = async (req, res, next) => {
  try {
    const student = await Student.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );

    if (!student) {
      return res.status(404).json({ message: "Student not found" });
    }

    res.status(200).json({ success: true, data: student });
  } catch (error) {
    next(error);
  }
};

// DELETE: remove one student
exports.deleteStudent = async (req, res, next) => {
  try {
    const student = await Student.findByIdAndDelete(req.params.id);

    if (!student) {
      return res.status(404).json({ message: "Student not found" });
    }

    res.status(200).json({
      success: true,
      message: "Student deleted successfully"
    });
  } catch (error) {
    next(error);
  }
};
```

**What the controller demonstrates**

| Controller method | Mongoose method | CRUD action |
|---|---|---|
| `getStudents` | `Student.find()` | Read all |
| `getStudentById` | `Student.findById()` | Read one |
| `createStudent` | `Student.create()` | Create |
| `updateStudent` | `Student.findByIdAndUpdate()` | Update |
| `deleteStudent` | `Student.findByIdAndDelete()` | Delete |

`{ new: true }` asks for the updated document to be returned. `runValidators: true` applies schema validation to the update operation.

### F. Routes: `routes/studentRoutes.js`

```javascript
const express = require("express");
const router = express.Router();

const {
  getStudents,
  getStudentById,
  createStudent,
  updateStudent,
  deleteStudent
} = require("../controllers/studentController");

router.get("/", getStudents);
router.get("/:id", getStudentById);
router.post("/", createStudent);
router.put("/:id", updateStudent);
router.delete("/:id", deleteStudent);

module.exports = router;
```

**Explanation:** `express.Router()` creates a separate router. Each route maps a method and path to the appropriate controller. The router is exported and mounted in `app.js`.

### G. Error middleware: `middleware/errorMiddleware.js`

```javascript
function errorMiddleware(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || err.status || 500;
  res.status(statusCode).json({
    success: false,
    message: statusCode === 500 ? "Internal Server Error" : err.message
  });
}

module.exports = errorMiddleware;
```

**Explanation:** Error middleware has **four parameters**: `(err, req, res, next)`. It is registered after routes so errors passed using `next(error)` reach it.

### H. Express configuration: `app.js`

```javascript
const express = require("express");
const cors = require("cors");

const studentRoutes = require("./routes/studentRoutes");
const errorMiddleware = require("./middleware/errorMiddleware");

const app = express();

app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.status(200).json({ message: "Student Management API is running" });
});

app.use("/api/students", studentRoutes);

// 404 handler: pass the error to the final error middleware.
app.use((req, res, next) => {
  const error = new Error(`Route not found: ${req.originalUrl}`);
  error.statusCode = 404;
  next(error);
});

// Register error middleware after routes and 404 handler.
app.use(errorMiddleware);

module.exports = app;
```

**Important order**

```text
Create Express application
   -> Register common middleware (CORS, JSON parser)
   -> Register route handlers
   -> Register 404 handler
   -> Register error-handling middleware
```

### I. Start the server: `server.js`

```javascript
require("dotenv").config();

const app = require("./app");
const connectDB = require("./config/db");

const PORT = process.env.PORT || 5000;

async function startServer() {
  await connectDB();

  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
}

startServer().catch(error => {
  console.error("Server startup failed:", error.message);
  process.exit(1);
});
```

**Why connect before listening?** This startup pattern waits for MongoDB connectivity before accepting application traffic. If the database connection fails at startup, the catch block reports the failure and exits rather than starting an API that cannot perform its database work.

### J. Test the project using Postman

| Method | URL | Purpose | Example body |
|---|---|---|---|
| `GET` | `http://localhost:5000/api/students` | Read all students | None |
| `GET` | `http://localhost:5000/api/students/ID` | Read one student | None |
| `POST` | `http://localhost:5000/api/students` | Create student | `{"name":"Rahul","age":21,"course":"MCA","city":"Agra"}` |
| `PUT` | `http://localhost:5000/api/students/ID` | Update student | `{"city":"Mathura"}` |
| `DELETE` | `http://localhost:5000/api/students/ID` | Delete student | None |

For the `POST` and `PUT` examples, select **Body -> raw -> JSON** in Postman. Replace `ID` with the actual `_id` returned by MongoDB.

### K. Complete architecture of this project

```text
Postman / React client
   -> HTTP request
   -> app.js
   -> express.json() / CORS middleware
   -> routes/studentRoutes.js
   -> controllers/studentController.js
   -> models/Student.js
   -> config/db.js connection
   -> MongoDB college database
   -> controller formats JSON response
   -> Express sends HTTP response
```

**Exam traps**

- A route does not normally contain all the database logic; it calls a controller.
- A controller does not define the document structure; the Mongoose schema does that.
- A model is created from a schema and provides database methods.
- `app.use(express.json())` must run before a route that reads JSON from `req.body`.
- Error middleware uses four parameters and is placed after routes.
- The database connection string belongs in `.env` or the host's environment settings, not in a public frontend file.
- `Student.find()` is a Mongoose model call; `db.students.find()` is a MongoDB shell command.

**Quick memory aid:** **R-C-M** = **R**oute receives/selects, **C**ontroller coordinates, **M**odel manages data. Middleware surrounds the request; config supplies settings.

**Supplementary completion:** The project layout follows the uploaded Node.js folder-structure and Student Management API examples. The Mongoose connection, schema/model and CRUD methods are aligned with the official Mongoose connection, schema, model and query guides. [Mongoose connections](https://mongoosejs.com/docs/connections.html) · [Schemas](https://mongoosejs.com/docs/guide.html) · [Models](https://mongoosejs.com/docs/models.html) · [Queries](https://mongoosejs.com/docs/queries.html) · [Express routing](https://expressjs.com/en/guide/routing.html) · [Express middleware](https://expressjs.com/en/guide/using-middleware.html).

### Project Active Recall

1. **Short answer:** State the responsibility of a route, controller, model, middleware and configuration file.
2. **Code concept:** Which file should contain `mongoose.connect()` in the project structure above?
3. **Conceptual:** Trace a `POST /api/students` request from React/Postman to MongoDB and back.
4. **Short answer:** Why must the error middleware be placed after the routes?
5. **Code concept:** Which Mongoose method is used in the example to update one student by `_id`?

**Answer key**

1. Route maps method/path; controller handles request/response and calls logic; model defines data structure/database methods; middleware runs in the request-response cycle; config stores setup such as DB connection settings.
2. `config/db.js`.
3. Request -> Express middleware -> route -> controller -> Student model -> MongoDB -> controller creates JSON response -> Express sends response.
4. So errors passed from route/controller code can reach the error-handling middleware after normal route processing.
5. `Student.findByIdAndUpdate()`.

**Common exam traps**

- A MongoDB **collection** contains documents; a document is one record.
- Do not mix MongoDB shell commands (`db.students.find()`) with Mongoose model methods (`Student.find()`).
- `$set` updates a field; `$inc` changes a numeric field by an increment.
- In `$sort`, `1` is ascending and `-1` is descending.
- `populate()` retrieves referenced details; the reference field itself stores an ObjectId reference in the example.

**Quick memory aid:** CRUD = **Create -> Read -> Update -> Delete**.

### Active Recall - Topic 6

1. **Short answer:** Define database, collection and document in MongoDB.
2. **Code concept:** Which operator changes a field value, and which operator increments a numeric value?
3. **Short answer:** Distinguish a Mongoose schema from a model.
4. **Conceptual:** What do `populate()` and aggregation do?

**Answer key**

1. Database stores collections; collection stores documents; document stores one record.
2. `$set` changes a specified field; `$inc` increments a numeric field.
3. Schema defines document structure; model provides methods to interact with a collection using the schema.
4. `populate()` retrieves referenced document details; aggregation processes documents to filter, group, sort or calculate results.

---

# 7. Authentication & Security

## 7.1 Authentication and Authorization

- **Authentication** answers: **Who are you?** It verifies a user's identity, commonly through login credentials.
- **Authorization** answers: **What are you allowed to do?** It checks whether an authenticated user has permission to access a resource or perform an action.
- Authentication normally happens before authorization.

**Example:** A user may be authenticated as a student but not authorized to open an administrator-only route.

## 7.2 Stateful vs Stateless

| Point | Stateful authentication | Stateless authentication |
|---|---|---|
| Server-side record | Server stores session state, commonly in a session store. | For a basic signed-token design, the server can validate the token without maintaining a per-user session record for every request. |
| Client sends | Usually a session ID in a cookie. | Usually a token in the `Authorization` header, or a token in a cookie. |
| Request check | Server uses the session ID to look up session data. | Server verifies the token's signature and relevant claims. |
| Logout/revocation | Server can destroy the stored session. | A self-contained token can remain valid until expiry unless a revocation/deny-list or other state check is added. |

**Memory aid:** **Stateful = server remembers the session; stateless = each request carries verifiable proof.** A cookie is a transport/storage mechanism and does not, by itself, tell you whether authentication is stateful or stateless.

## 7.3 JWT Authentication

**JWT** means **JSON Web Token**. It is a compact token format used to carry claims between parties. A typical signed JWT has three Base64URL-encoded parts separated by dots:

```text
HEADER.PAYLOAD.SIGNATURE
```

- **Header:** identifies token type and signing algorithm.
- **Payload:** contains claims, such as a user identifier and token expiry (`exp`).
- **Signature:** lets the server verify that the token has not been altered and was signed using the expected key/secret.
- A signed JWT is **not automatically encrypted**. Do not put passwords, private credentials or other secrets in its payload.

**Login and protected-request flow**

```text
User submits credentials
   -> Server finds user record
   -> Bcrypt compares submitted password with stored hash
   -> If valid, server signs a JWT with a secret/private key and expiry
   -> Client receives token
   -> Client sends Authorization: Bearer <token>
   -> Authentication middleware verifies signature and expiry
   -> Route continues or request is rejected
```

**Create and verify a token using `jsonwebtoken`**

```javascript
const jwt = require("jsonwebtoken");

// After the submitted password has been verified:
const token = jwt.sign(
  { userId: user._id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: "1h" }
);

// On a later request:
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

- `jwt.sign()` creates a signed token.
- `jwt.verify()` checks the token. It can fail if the token is malformed, has an invalid signature or has expired.
- Put the signing secret in a server-side environment variable such as `JWT_SECRET`; never expose it in React code.
- The client commonly sends the token as `Authorization: Bearer <token>`.
- Use an expiry appropriate to the application's security needs and plan how renewal/revocation is handled.

## 7.4 Password Hashing using Bcrypt

**Hashing** transforms a password into a one-way password hash. It is not encryption: the application does not decrypt the stored hash to recover the original password.

- **Bcrypt** is a password-hashing algorithm/library designed for password storage.
- It uses a salt so that equal passwords do not necessarily produce equal stored hashes.
- The work factor (often called salt rounds/cost) controls the computational cost. It should be selected and reviewed for the application's deployment environment.
- Store the **hash**, never the plaintext password.
- On login, use `bcrypt.compare()` to check the submitted password against the saved hash.
- Use the asynchronous API in a Node.js server; the Bcrypt project documentation warns that synchronous hashing can block the event loop.

**Register: hash before saving**

```javascript
const bcrypt = require("bcrypt");

async function registerUser(password) {
  const passwordHash = await bcrypt.hash(password, 10); // 10 is an example cost
  // Save passwordHash in the user record - never save the plaintext password.
  return passwordHash;
}
```

**Login: compare with stored hash**

```javascript
async function verifyLogin(enteredPassword, user) {
  const passwordIsCorrect = await bcrypt.compare(
    enteredPassword,
    user.passwordHash
  );
  return passwordIsCorrect;
}
```

## 7.5 Authorization and Protected Routes

- A **protected route** is an endpoint that requires authentication before it returns protected information or performs a protected action.
- Authentication middleware verifies identity and attaches trusted user information to the request.
- Authorization logic then checks roles or permissions.
- **401 Unauthorized** is commonly used when valid authentication is missing or invalid.
- **403 Forbidden** is used when the user is authenticated but lacks permission for the requested action.

**JWT authentication middleware example**

```javascript
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
  const authHeader = req.get("Authorization") || "";
  const token = authHeader.startsWith("Bearer ")
    ? authHeader.slice(7)
    : null;

  if (!token) {
    return res.status(401).json({ message: "Authentication required" });
  }

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch (error) {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}

function requireAdmin(req, res, next) {
  if (req.user.role !== "admin") {
    return res.status(403).json({ message: "Access denied" });
  }
  next();
}

// Authentication and then role authorization:
app.get("/api/admin/reports", authenticateToken, requireAdmin, (req, res) => {
  res.json({ message: "Admin report" });
});
```

**Middleware order**

```text
Incoming request
   -> Read Bearer token
   -> Verify signature and expiry
   -> Attach verified claims to req.user
   -> Check role/permission
   -> Execute protected route
```

## 7.6 Complete Authentication Flow: Frontend and Backend

Authentication is not completed by React alone or by the backend alone. The **frontend collects and sends credentials**, while the **backend verifies identity and decides whether to issue or accept proof of authentication**.

### A. Registration flow

**Frontend steps**

1. Display a registration form (for example, name, email and password).
2. Read form values using React state and event handlers.
3. Send the values to the backend using an HTTP `POST` request with JSON.
4. Display the success or validation message returned by the backend.

**Backend steps**

1. Receive `POST /api/auth/register`.
2. Validate required fields and the email/user uniqueness rule.
3. Hash the password using Bcrypt; never store the plain password.
4. Save the user's details and password hash through the User model.
5. Return an appropriate JSON response (commonly `201 Created` on successful creation).

```text
React registration form
   -> POST /api/auth/register
   -> Express route and validation middleware
   -> Controller checks input
   -> Bcrypt hashes password
   -> User model saves user in MongoDB
   -> JSON success/error response
   -> React displays message
```

### B. Login and JWT creation

**Frontend steps**

1. Collect email and password from the login form.
2. Send them to `POST /api/auth/login` over HTTPS in a real deployment.
3. Read the JSON response after checking whether the request succeeded.
4. Keep the returned token available to the application using an appropriate token-handling strategy. Do not expose the signing secret in React.

**Backend steps**

1. Find the user record by email.
2. If the user does not exist, reject the login.
3. Use `bcrypt.compare()` to compare the submitted password with the saved hash.
4. If comparison fails, reject the login.
5. If successful, create a signed JWT using the user's identifier and any required claims such as role, with an expiry.
6. Return the token or set it in an appropriately protected cookie, depending on the design.

```text
React login form
   -> POST /api/auth/login { email, password }
   -> Express login route
   -> Find user in MongoDB
   -> bcrypt.compare(entered password, saved hash)
   -> If valid: jwt.sign(user identifier, secret, expiry)
   -> Return token / protected cookie
   -> React records login state
```

### C. Frontend login request (illustrative Fetch example)

```javascript
async function login(email, password) {
  const response = await fetch("/api/auth/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email, password })
  });

  if (!response.ok) {
    throw new Error("Login failed");
  }

  const data = await response.json();
  return data.token;
}
```

This function sends credentials and returns the token from the response. A React component can call it from its submit handler and then update the application's login state. A real application must also show an error/loading state and use HTTPS.

### D. Accessing a protected backend API

After login, the frontend sends the token with a protected request when the application uses Bearer-token authentication:

```javascript
async function getMyProfile(token) {
  const response = await fetch("/api/profile", {
    headers: {
      Authorization: `Bearer ${token}`
    }
  });

  if (!response.ok) {
    throw new Error("Could not load profile");
  }

  return response.json();
}
```

The token is sent in the `Authorization` header as `Bearer <token>`. The backend must verify it; merely receiving a token or decoding its payload does not authenticate the user.

### E. Backend protected-request sequence

1. Authentication middleware reads the `Authorization` header.
2. It checks for the `Bearer ` prefix and extracts the token.
3. `jwt.verify()` verifies the signature and expiry using the server-side secret/key.
4. If invalid or absent, return `401` and stop the route.
5. If valid, attach verified claims to `req.user` and call `next()`.
6. Authorization middleware checks the user's role/permission.
7. If the user lacks permission, return `403`; otherwise continue to the controller.

```text
Protected request
   -> Authorization: Bearer <token>
   -> Authentication middleware
   -> jwt.verify()
   -> Verified identity in req.user
   -> Authorization / role check
   -> Controller accesses resource
   -> HTTP response
```

### F. Frontend vs backend responsibility

| Frontend (React) | Backend (Node.js/Express) |
|---|---|
| Shows login/registration forms. | Exposes registration/login routes. |
| Collects form values and sends requests. | Validates request data. |
| Displays login errors and success state. | Finds users and checks password hashes. |
| Sends JWT/cookie with later API requests according to the chosen design. | Creates and verifies JWTs or validates the session cookie. |
| Hides or displays UI based on login/role state. | Enforces authorization on every protected API request. |
| Must not contain JWT signing secrets or database passwords. | Keeps secrets and database credentials in server-side environment variables. |

**Exam point:** Hiding an Admin button in React is not security by itself. The backend must also check the user's role before performing an Admin-only operation.

### G. Logout concept

- With a server-side session, the backend destroys the session and clears the session cookie.
- With a self-contained JWT, removing the token from the client prevents that client from sending it again, but a copied token may remain valid until expiry unless the system also uses revocation/deny-list or server-side state.
- If the JWT is stored in a cookie, logout should clear the cookie using matching cookie options; server-side revocation may still be needed for immediate invalidation.

**Common exam traps**

- React does not verify the JWT signature; the backend does.
- A role check is authorization, not authentication.
- A token should not be trusted merely because it was decoded; verify its signature and claims.
- A JWT is signed, not automatically encrypted.
- A frontend-only check cannot protect a backend API.
- Credentials and tokens should be sent over HTTPS in a real deployment.

**Quick memory aid:** **Collect -> Send -> Verify -> Token -> Attach -> Authorize -> Respond.**

### Authentication Active Recall

1. **Short answer:** List the main frontend and backend steps during registration.
2. **Conceptual:** Why does the backend use `bcrypt.compare()` rather than decrypting a saved password hash?
3. **Code concept:** Which HTTP header commonly carries a JWT in Bearer-token authentication?
4. **Short answer:** What is the difference between authentication middleware and role-authorization middleware?
5. **Conceptual:** Why is hiding a button in React not enough to protect an Admin API?

**Answer key**

1. Frontend collects and sends form values; backend validates, hashes the password and saves the user record; React displays the response.
2. Bcrypt is a one-way password-hashing algorithm; `compare()` checks the entered password against the stored hash.
3. `Authorization: Bearer <token>`.
4. Authentication verifies identity/token; authorization checks what that identity is permitted to do.
5. A user can call the API directly; the backend must enforce the role/permission check.

**Common exam traps and security reminders**

- Authentication and authorization are not the same.
- Bcrypt is hashing, not reversible encryption.
- Never save plaintext passwords.
- A JWT signature protects integrity; it does not hide the payload.
- Do not trust a token merely because it can be decoded; verify it.
- Do not put `JWT_SECRET` in frontend code or a public `VITE_` variable.
- A JWT expiry does not by itself provide immediate revocation. Explain revocation/deny-list or session state if asked about logout or forced invalidation.
- Check roles/permissions after authentication; valid login does not imply administrator access.

**Supplementary completion:** These definitions and code patterns complete the course gaps using the `jsonwebtoken` and `bcrypt` project documentation. The JWT library explicitly distinguishes verification from decoding; do not use unverified decoded payloads as trusted identity data. [jsonwebtoken documentation](https://github.com/auth0/node-jsonwebtoken) · [Bcrypt documentation](https://github.com/kelektiv/node.bcrypt.js).

### Active Recall - Topic 7

1. **Short answer:** Distinguish authentication from authorization.
2. **Comparison:** What is the main difference between stateful and stateless authentication?
3. **Short answer:** Name the three parts of a signed JWT and explain what its signature does.
4. **Code concept:** What does `bcrypt.compare(enteredPassword, user.passwordHash)` check?
5. **Conceptual:** What is the difference between HTTP 401 and 403 in a protected-route flow?

**Answer key**

1. Authentication verifies identity; authorization checks permissions.
2. Stateful authentication stores session data on the server; stateless token authentication validates a token carried with each request without requiring a per-user session record in the basic design.
3. Header, payload and signature. The signature allows the server to detect tampering and verify the token using the configured key/secret.
4. It checks whether the entered password matches the saved Bcrypt hash; it does not decrypt the hash.
5. 401 means authentication is missing/invalid; 403 means identity is known but permission is insufficient.

---

# 8. Session and Cookies

## 8.1 Sessions and Cookies

- A **cookie** is a small name-value piece of data stored by the browser for a website. The browser sends applicable cookies with later HTTP requests to that site, subject to cookie scope and security attributes.
- A **session** is server-side state associated with a client. In a common Express session design, the server stores the session data and the browser stores only a session identifier in a cookie.
- The cookie is therefore often the way the browser carries the **session ID**; the session data itself remains on the server.

| Point | Cookie | Server-side session |
|---|---|---|
| Main location | Browser/client. | Server-side session store. |
| Typical content | A small value or identifier. | User/session data such as a user ID or cart state. |
| Sent on request | Browser sends applicable cookies automatically. | Client normally sends the session ID cookie; server looks up the session. |
| Expiry | Session cookie or persistent cookie, depending on expiry attributes. | Session expiry is controlled by application/session-store settings; the ID cookie also has cookie expiry settings. |
| Security point | Cookie flags control browser handling and transmission. | Session data is not exposed in the cookie in the usual `express-session` model; protect the session ID. |

**Do not confuse two uses of the word session**

- A **session cookie** is a browser cookie without an explicit `Expires` or `Max-Age` attribute. It is generally removed when the browser session ends, subject to browser session-restore behaviour.
- A **server-side login session** is the server's stored record of an authenticated user's state. It may be represented in the browser by a session ID cookie.

## 8.2 `Set-Cookie` Header

**`Set-Cookie` is an HTTP response header**, not a JavaScript function. The server sends it to tell the browser to create or update a cookie.

**Example response header**

```http
Set-Cookie: sessionId=opaque-random-id; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=3600
```

Common attributes:

| Attribute | Meaning |
|---|---|
| `Expires` | Absolute expiry date/time for the cookie. |
| `Max-Age` | Lifetime in seconds from the time the cookie is set. |
| `HttpOnly` | Prevents browser JavaScript from reading the cookie through APIs such as `document.cookie`; the browser can still send it with matching HTTP requests. |
| `Secure` | Restricts sending the cookie to secure HTTPS connections (with localhost special handling by browsers). |
| `SameSite` | Controls whether the cookie is sent with cross-site requests. Common values are `Strict`, `Lax` and `None`; `None` requires `Secure`. |
| `Path` | Limits the URL paths for which the browser sends the cookie. |
| `Domain` | Controls which host/domain can receive the cookie. |

**Setting a cookie in Express**

```javascript
app.get("/set-preference", (req, res) => {
  res.cookie("theme", "dark", {
    maxAge: 60 * 60 * 1000, // Express option uses milliseconds
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/"
  });

  res.json({ message: "Preference cookie set" });
});
```

Express `res.cookie()` creates the `Set-Cookie` response header. The browser stores the cookie and sends it on later matching requests. For a cross-site frontend/backend arrangement, cookie and CORS configuration must be deliberately matched; do not assume a cookie will be sent cross-site by default.

## 8.3 Express Session Example

Install the package:

```bash
npm install express-session
```

Basic configuration example:

```javascript
const session = require("express-session");

app.use(session({
  name: "app.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 60 * 60 * 1000
  }
}));
```

After verifying a user's credentials, the application can place a small identifier in the session:

```javascript
req.session.userId = user._id;
```

On later requests, the session middleware loads the associated server-side session. To log out, destroy the session:

```javascript
req.session.destroy(err => {
  if (err) return res.status(500).json({ message: "Logout failed" });
  res.clearCookie("app.sid", {
    path: "/",
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax"
  });
  res.json({ message: "Logged out" });
});
```

**Production caution:** The default `MemoryStore` provided by `express-session` is intended for development/debugging, not production. Use a suitable persistent session store. Store the session signing secret in an environment variable. Regenerate a session ID after successful login to reduce session-fixation risk.

**Common exam traps**

- `Set-Cookie` travels from server to browser in a response; `Cookie` is sent by browser to server in a request.
- `HttpOnly` does not stop the browser from sending the cookie; it stops JavaScript from reading it through normal cookie APIs.
- `Secure` means HTTPS-only transmission; it does not encrypt the entire application or make an unsafe site secure.
- In the standard Express session model, the browser holds the session ID, not the complete server-side session record.
- A cookie can exist without a login session, for example, a theme preference.

**Quick memory aid:** **Set-Cookie = server sets; Cookie = browser sends. Session = server remembers; cookie = browser carries.**

**Supplementary completion:** Session storage behaviour is based on the Express Session middleware documentation; cookie attributes and session-cookie expiry follow MDN's HTTP cookie documentation. [Express session](https://expressjs.com/en/resources/middleware/session.html) · [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) · [Express response cookie method](https://expressjs.com/en/5x/api/response/#res.cookie).

### Active Recall - Topic 8

1. **Short answer:** What is a cookie, and what is a server-side session?
2. **Conceptual:** In the usual `express-session` design, what is stored in the browser and what is stored on the server?
3. **Short answer:** Distinguish the `Set-Cookie` response header from the `Cookie` request header.
4. **Code concept:** What do `HttpOnly`, `Secure` and `SameSite` control?
5. **Conceptual:** Why should Express's default in-memory session store not be used as the production session store?

**Answer key**

1. A cookie is browser-stored data; a server-side session is state maintained on the server for a client.
2. The browser stores the session ID in a cookie; the server-side session store holds the session data.
3. `Set-Cookie` tells the browser to create/update a cookie; `Cookie` carries matching cookie values from browser to server.
4. `HttpOnly` restricts JavaScript access; `Secure` restricts transmission to HTTPS; `SameSite` controls cross-site sending.
5. The middleware documentation states that the default MemoryStore is for development/debugging and is not designed for production or multi-process scale.

---

# 9. Application Integration

## 9.1 Connecting React with Express APIs

The uploaded React notes demonstrate fetching data in a React component, parsing JSON, storing the data in state and rendering a list. The Node/Express notes demonstrate Express endpoints such as `/api/students` and returning JSON.

**Combined request path using those two source patterns**

```text
React component
   -> fetch("/api/students")
   -> Express route
   -> Controller / backend processing
   -> Database operation when required
   -> Express sends JSON response
   -> response.json()
   -> setStudents(data)
   -> React renders the list
```

**Important building blocks**

- React `useEffect` is shown for an initial API call.
- `fetch()` returns a Promise.
- `response.json()` parses the response body.
- `useState` stores the returned data.
- The React list uses `map()` and a stable `key`.
- The backend uses an Express route and can respond using `res.json(...)`.
- **CORS (Cross-Origin Resource Sharing)** is a browser-enforced mechanism through which a server indicates which other web origins may read its responses. It is relevant when the React frontend and Express API use different origins (for example, separate Vercel and Render hostnames). Configure the backend to allow the intended frontend origin; CORS is not authentication or authorization.

**Basic Express CORS configuration**

```javascript
const cors = require("cors");
app.use(cors({ origin: process.env.CLIENT_ORIGIN }));
```

When cookie-based credentials are used across origins, client and server CORS/credential settings and cookie attributes must be configured together; do not use a wildcard origin with credentialed requests.

\newpage

## 9.2 File Upload

A **file upload** sends a file from the client to the server as part of an HTTP request. Browser forms commonly send files using **`multipart/form-data`**.

**Complete upload flow**

```text
User selects a file in React
   -> React places the File in FormData
   -> Browser sends multipart/form-data request
   -> Express route receives request
   -> Multer middleware parses the multipart request
   -> req.file contains uploaded-file information
   -> Server validates and stores the file
   -> Express returns upload result
```

**Client-side example (React + FormData)**

```jsx
function FileUpload() {
  const [file, setFile] = useState(null);

  async function handleUpload(event) {
    event.preventDefault();
    if (!file) return;
    const formData = new FormData();
    formData.append("file", file); // must match upload.single("file")

    const response = await fetch("/api/upload", {
      method: "POST",
      body: formData
    }); // Do not set Content-Type manually; the browser adds the boundary.

    if (!response.ok) throw new Error("Upload failed");
    console.log(await response.json());
  }

  return <form onSubmit={handleUpload}>
    <input type="file" onChange={e => setFile(e.target.files[0])} />
    <button type="submit">Upload</button>
  </form>;
}
```

**Server-side example (Express + Multer)**

```bash
npm install multer
```

```javascript
const multer = require("multer");
const upload = multer({
  dest: "uploads/",
  limits: { fileSize: 5 * 1024 * 1024, files: 1 },
  fileFilter: (req, file, cb) => {
    const allowed = ["image/jpeg", "image/png"];
    cb(allowed.includes(file.mimetype) ? null : new Error("Invalid type"),
       allowed.includes(file.mimetype));
  }
});

app.post("/api/upload", upload.single("file"), (req, res) => {
  if (!req.file) return res.status(400).json({ message: "No file" });
  res.status(201).json({
    message: "Uploaded", filename: req.file.filename, size: req.file.size
  });
});
```

- `upload.single("file")` accepts one file from the form field named `file`.
- Multer adds file information to `req.file` and text form fields to `req.body`.
- `limits` can restrict file size and number of files; `fileFilter` can accept or reject files.
- A multiple-file form can use an appropriate Multer method such as `upload.array(...)`; the field name must match the client form.

**Upload safety checklist**

- Set file-size, file-count and field-count limits.
- Validate file type on the server. Do not trust only the filename extension or the client-supplied MIME type; check the actual file content/signature where appropriate.
- Generate server-controlled storage names; treat `originalname` as untrusted input.
- Store uploads outside publicly executable locations, and control who can retrieve them.
- Require authentication/authorization when the upload belongs to a user or private record.
- Use malware scanning and a dedicated object-storage service when the application's risk and scale require it.
- Provide error handling for rejected, missing or oversized files.

**Common exam traps**

- `fs.readFile()` reads a file already available to Node.js; it is not the browser-to-server upload mechanism.
- Multer handles `multipart/form-data`; it does not parse ordinary JSON request bodies as file uploads.
- The input's `name`/FormData field and `upload.single(...)` field name must match.
- Do not manually set the multipart `Content-Type` header when using browser `FormData`; the browser must add the boundary.

**Supplementary completion:** The server example follows the official Multer middleware API, including `req.file`, `req.body`, `limits` and `fileFilter`. [Multer documentation](https://expressjs.com/en/resources/middleware/multer/).

\newpage

## 9.3 Deployment of MERN Applications using Render/Vercel

**Deployment** means publishing the application so users can access it over the internet. In a typical MERN deployment, the React frontend and Node/Express backend are built and hosted as separate services; MongoDB must be reachable by the backend.

**Deployment architecture**

```text
Browser
   -> React frontend (Vercel or a static-site host)
   -> HTTPS API request
   -> Node.js + Express backend (Render Web Service)
   -> MongoDB database
   -> JSON response returns to React
```

### A. Prepare the application

1. Confirm the frontend works locally and run its production build (`npm run build` for a typical Vite React project).
2. Confirm the backend starts using a production start command such as `npm start`.
3. Make the backend listen on the port supplied by the hosting platform:

```javascript
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`API listening on ${PORT}`));
```

4. Move private settings into environment variables, for example `MONGODB_URI`, `JWT_SECRET`, `SESSION_SECRET`, `CLIENT_ORIGIN` and `NODE_ENV`.
5. Ensure `.env` and `node_modules/` are in `.gitignore`; commit the lockfile and application source to Git.
6. Test all API routes locally using Postman before deployment.

### B. Deploy the backend to Render

1. Push the backend code to a Git repository.
2. In Render, choose **New -> Web Service** and connect the repository.
3. Select the backend root directory if the repository contains both frontend and backend folders.
4. Set the runtime/language to Node. A typical build command is `npm install` (or `npm ci` when using a committed lockfile); set the start command to the project's production command, such as `npm start` or `node app.js`.
5. Add server-side environment variables in the Render service settings. Examples: `MONGODB_URI`, `JWT_SECRET`, `SESSION_SECRET`, `CLIENT_ORIGIN` and `NODE_ENV`.
6. Deploy and inspect the build/runtime logs. Copy the public backend URL, for example `https://your-api.onrender.com`.
7. Test the deployed health route and CRUD endpoints in Postman.

Render connects to a Git repository and can build/deploy when commits are pushed to the linked branch. Its Node/Express quickstart documents the web-service flow and configurable build/start commands.

### C. Deploy the React frontend to Vercel

1. Push the frontend code to a Git repository.
2. In Vercel, choose **New Project**, import the repository and set the frontend root directory if the frontend is in a subfolder.
3. Select the correct framework preset (for example, Vite for a Vite-built React application). Confirm the build command and output directory. A typical Vite build uses `npm run build` and outputs `dist`.
4. Add a public API base URL environment variable, for example `VITE_API_BASE_URL=https://your-api.onrender.com`.
5. In frontend code, read it using `import.meta.env.VITE_API_BASE_URL` and construct API paths from that base URL.
6. Deploy, open the generated website URL and test the complete frontend-to-backend flow.

**Important:** Vite variables prefixed with `VITE_` are exposed to client-side code in the built bundle. Store only public configuration (such as the public API base URL) there. Never put `JWT_SECRET`, database passwords or private API keys in a `VITE_` variable.

### D. Connect and verify all three layers

- Set the backend CORS configuration to allow the deployed frontend origin.
- Set the backend's `MONGODB_URI` to the correct database connection string in the hosting platform's secret/environment settings.
- Confirm the backend can connect to MongoDB from the hosted environment.
- Check login, protected routes, create/read/update/delete and file upload against the deployed API.
- Check browser developer tools and hosting logs for failed network requests, CORS errors, missing environment variables and server errors.
- Re-run the frontend build and redeploy after changing build-time frontend environment variables.

**Render vs Vercel (exam comparison)**

| Platform use in this deployment example | Typical responsibility |
|---|---|
| **Render Web Service** | Runs the Node.js/Express API process and accepts HTTP requests. |
| **Vercel** | Builds and serves the React frontend, commonly as static assets. |
| **MongoDB** | Stores the application's persistent documents; it is not replaced by either frontend or backend hosting. |

Both platforms have broader capabilities; this table describes one straightforward split for a MERN learning project, not an exclusive rule.

**Common deployment errors**

- Hard-coding `localhost` in the deployed React application; use the deployed API base URL.
- Backend listens on a fixed development port instead of `process.env.PORT`.
- Missing environment variables on the hosting platform.
- Frontend sends requests to the wrong API URL or the backend CORS policy does not allow the deployed frontend origin.
- Private secrets are committed to Git or exposed through frontend variables.
- Build command, root directory or output directory is incorrect.
- A deployment is declared successful without testing API connectivity and database access.

**Quick memory aid:** **Prepare -> Push -> Configure -> Deploy -> Test -> Monitor.**

**Supplementary completion:** Deployment steps are based on the official Render Node/Express and environment-variable guides, Vercel Git/Vite deployment guidance and Render static-site documentation. [Render Node/Express](https://render.com/docs/deploy-node-express-app) · [Render environment variables](https://render.com/docs/configure-environment-variables) · [Vercel Git deployments](https://vercel.com/docs/git) · [Vercel Vite](https://vercel.com/docs/frameworks/frontend/vite).

### Active Recall - Topic 9

1. **Conceptual:** Trace how a React component receives student data from an Express API.
2. **Short answer:** Which Axios property contains the response body, and how does Fetch parse JSON?
3. **Code concept:** What is the purpose of `FormData` and Multer's `upload.single("file")`?
4. **Conceptual:** Why must the frontend API URL and backend environment variables be configured separately during deployment?
5. **Short answer:** Name the typical responsibilities of Vercel, Render Web Service and MongoDB in the deployment architecture described above.

**Answer key**

1. React calls the API -> Express route receives the request -> backend processes it -> server returns JSON -> React parses JSON -> state updates -> UI renders.
2. Axios uses `response.data`; Fetch uses `await response.json()`.
3. `FormData` packages the file for a multipart HTTP request; Multer parses the request and exposes the uploaded file as `req.file`.
4. The React bundle needs the public deployed API URL, while private backend secrets and database credentials must remain server-side.
5. Vercel serves the React frontend; Render runs the Express API; MongoDB stores persistent documents.

---

# APPENDIX A - Complete JavaScript Revision from the Three Handwritten PDFs

This appendix collects the JavaScript fundamentals shown across `js1.pdf`, `Js2.pdf` and `Js3.pdf`. The syllabus-focused ES6 topics, Promises and Async/Await remain in **Topic 2**. This appendix is added for the mid-term JavaScript coverage requested in the handwritten class note.

## A.1 What is JavaScript?

- **JavaScript** is a high-level, dynamically typed programming language used to create interactive applications and webpage behaviour.
- A webpage is commonly understood through three roles:

| Technology | Main role |
|---|---|
| **HTML** | Structure / skeleton of the page. |
| **CSS** | Design / appearance / layout. |
| **JavaScript** | Behaviour / functionality / interaction. |

**Example:** HTML creates a button, CSS gives it colour and spacing, and JavaScript responds when the user clicks it.

### Ways to include JavaScript in HTML

**1. Inline JavaScript** - code placed directly in an HTML event attribute. The notes show this as possible but generally to be avoided in larger applications.

```html
<button onclick="alert('Hello!')">Click Me</button>
```

**2. Internal JavaScript** - code written inside a `<script>` element in the HTML file.

```html
<body>
  <h1>Hello</h1>
  <script>
    console.log("Hello JavaScript");
  </script>
</body>
```

**3. External JavaScript** - JavaScript is kept in a separate `.js` file and linked from HTML.

```html
<script src="script.js" defer></script>
```

```javascript
// script.js
console.log("Hello from the external file");
```

- The handwritten notes explain that **`defer`** allows the browser to download the script while parsing HTML and execute it after the document has been parsed. This is useful when the script needs to interact with DOM elements.
- JavaScript can be tested in the browser developer tools: open **Inspect -> Console** and enter JavaScript statements.

### Comments

```javascript
// Single-line comment

/*
  Multi-line comment
*/
```

Comments are ignored by the JavaScript engine; they are used to explain code.

## A.2 Variables: `var`, `let` and `const`

- A **variable** is a named reference used to store or access a value.
- The notes recommend preferring `const`, using `let` when reassignment is needed, and understanding `var` in older code.

| Keyword | Scope/behaviour from the notes | Reassignment |
|---|---|---|
| `var` | Function-scoped rather than block-scoped; has different hoisting behaviour. | Allowed. |
| `let` | Block-scoped. | Allowed. |
| `const` | Block-scoped; binding cannot be reassigned. | Not allowed. |

```javascript
let age = 28;
age = 25; // allowed

const country = "India";
// country = "USA"; // TypeError: reassignment is not allowed

const student = { name: "Ram" };
student.name = "Sachin"; // property can be changed
```

**Important:** `const` protects the variable binding from reassignment. It does not automatically freeze an object's properties.

## A.3 JavaScript Data Types

The handwritten notes list these **primitive data types**:

| Data type | Example |
|---|---|
| String | `"Ram"` |
| Number | `27`, `5027.50` |
| BigInt | `12345678901234567890n` |
| Boolean | `true`, `false` |
| Undefined | `let username;` |
| Null | `const users = null;` |
| Symbol | `const id = Symbol("id");` |

**`typeof` examples**

```javascript
console.log(typeof "pawan"); // "string"
console.log(typeof 10);       // "number"
console.log(typeof true);     // "boolean"
console.log(typeof null);     // "object" (JavaScript language quirk)
```

### Type conversion

**Explicit conversion** means the programmer requests a conversion.

```javascript
const number = 500;
const text = String(number); // "500"

const value = "100";
const numericValue = Number(value); // 100

console.log(Boolean(1)); // true
console.log(Boolean(0)); // false
```

**Falsy values shown in the notes**

- `false`
- `0` and `-0`
- `0n`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

Most other values are truthy.

### Type coercion

**Type coercion** is JavaScript's automatic conversion of values during an operation.

```javascript
console.log("5" + 2); // "52" - number is converted to string
console.log("5" - 2); // 3 - string is converted to number
```

**Exam trap:** `typeof null` returns `"object"`; do not write `"null"` as its `typeof` result.

## A.4 Operators

### Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Remainder | `a % b` |
| `**` | Exponentiation | `a ** b` |

### Increment and decrement

- `++` increases a number by one.
- `--` decreases a number by one.
- **Prefix** changes the value first and then evaluates the expression.
- **Postfix** evaluates the current value first and then changes it.

```javascript
let a = 10;
let b = ++a; // a = 11, b = 11

let x = 10;
let y = x++; // x = 11, y = 10
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `==` | Loose equality; allows type conversion. |
| `===` | Strict equality; compares value and type. |
| `!=` | Loose not-equal. |
| `!==` | Strict not-equal. |
| `>` / `<` | Greater than / less than. |
| `>=` / `<=` | Greater than or equal / less than or equal. |

```javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

**Exam rule:** Prefer `===` and `!==` when a strict comparison is required.

### Logical operators

| Operator | Meaning |
|---|---|
| `&&` | AND - true when both operands are truthy. |
| `||` | OR - true when at least one operand is truthy. |
| `!` | NOT - reverses truthiness. |

```javascript
console.log(true && true);  // true
console.log(true || false); // true
console.log(!true);         // false
```

### Assignment operators

- `=` assigns a value.
- Compound examples: `+=`, `-=`, `*=`, `/=`, `%=`.

```javascript
let total = 10;
total += 5; // same effect as total = total + 5
```

### Conditional (ternary) operator

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

```javascript
const age = 20;
const status = age >= 18 ? "Eligible" : "Not eligible";
```

## A.5 Conditional Statements

### `if`

```javascript
const age = 20;
if (age >= 18) {
  console.log("Eligible");
}
```

### `if...else`

```javascript
const age = 16;
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

### `else if`

```javascript
const marks = 85;

if (marks >= 90) {
  console.log("A++");
} else if (marks >= 80) {
  console.log("A");
} else if (marks >= 60) {
  console.log("B");
} else {
  console.log("C");
}
```

### Nested condition

```javascript
const age = 25;
const hasLicense = true;

if (age >= 18) {
  if (hasLicense) {
    console.log("Can Drive");
  }
}
```

### `switch` statement

`switch` selects a matching case. Use `break` to exit a case and `default` when no case matches.

```javascript
const role = "Admin";

switch (role) {
  case "Admin":
    console.log("Admin Dashboard");
    break;
  case "Student":
    console.log("Student Dashboard");
    break;
  case "Teacher":
    console.log("Teacher Dashboard");
    break;
  default:
    console.log("Unknown Role");
}
```

**Common trap:** Omitting `break` can cause execution to continue into the following case (fall-through).

## A.6 Loops and Loop Control

A **loop** repeats a block of code while its condition is satisfied.

### `for` loop

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

A `for` loop has three main parts:

1. **Initialization** - starting value (`let i = 1`).
2. **Condition** - continue while true (`i <= 5`).
3. **Update** - increment/decrement (`i++`).

### `while` loop

```javascript
let i = 1;
while (i <= 5) {
  console.log(i);
  i++;
}
```

### `do...while` loop

```javascript
let i = 1;
do {
  console.log(i);
  i++;
} while (i <= 5);
```

**Difference:** `while` checks the condition before its body; `do...while` executes the body once before checking the condition.

### `break`

- `break` exits the nearest loop or `switch` immediately.

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 5) {
    break;
  }
  console.log(i); // 1, 2, 3, 4
}
```

### `continue`

- `continue` skips the current iteration and moves to the next iteration.

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue;
  }
  console.log(i); // 1, 2, 4, 5
}
```

**Memory trick:** `break` = stop the loop; `continue` = skip this turn.

## A.7 Functions and Scope

A **function** is a reusable block of code designed to perform a particular task.

### Function declaration, parameters and return

```javascript
function add(a, b) {
  return a + b;
}

const result = add(5, 9);
console.log(result); // 14
```

- **Parameters** are the names in the function definition (`a`, `b`).
- **Arguments** are the values passed when calling it (`5`, `9`).
- `return` sends a result back to the caller.

### Function without parameters

```javascript
function greet() {
  console.log("Hello everyone");
}

greet();
```

### Default parameters

```javascript
function greet(name = "Guest") {
  console.log(`Hello ${name}`);
}

greet();        // Hello Guest
greet("Ram");  // Hello Ram
```

### Function expression

A function can be assigned to a variable.

```javascript
const greet = function () {
  console.log("Hello");
};

greet();
```

### Arrow function

```javascript
const add = (a, b) => {
  return a + b;
};

// Short expression body: implicit return
const square = n => n * n;
```

An arrow function with a block body needs an explicit `return` when a value must be returned. The expression-body form returns the expression automatically.

### Scope

**Scope** determines where a variable can be accessed.

| Scope | Meaning |
|---|---|
| Global scope | Declared outside functions/blocks and accessible in the relevant global scope. |
| Local/function scope | A local variable can be used inside its function. |
| Lexical scope | An inner function can access variables from its surrounding outer scope. |

```javascript
const name = "Rahul"; // global scope example

function outer() {
  const message = "Hello"; // local to outer()

  function inner() {
    console.log(message); // inner can access outer's variable
  }

  inner();
}

outer();
```

- A variable declared inside a function is not directly available outside that function.
- The notes connect lexical scope to closures: an inner function can access the variables from the surrounding scope.

## A.8 Strings and Common String Methods

A **string** is a collection/sequence of characters. String examples use single quotes, double quotes or backticks.

```javascript
const text = "Sachin";
```

| Property/method | Purpose | Example |
|---|---|---|
| `.length` | Number of characters. | `text.length` |
| `.toUpperCase()` | Convert to uppercase. | `text.toUpperCase()` |
| `.toLowerCase()` | Convert to lowercase. | `text.toLowerCase()` |
| `.includes(value)` | Check whether text contains a value. | `text.includes("ach")` |
| `.startsWith(value)` | Check starting characters. | `text.startsWith("Sa")` |
| `.endsWith(value)` | Check ending characters. | `text.endsWith("in")` |
| `.indexOf(value)` | Return first matching index; `-1` if not found. | `text.indexOf("S")` |
| `.slice(start, end)` | Return a portion of the string. | `text.slice(0, 3)` |
| `.replace(old, new)` | Replace matching text. | `text.replace("Sa", "Ra")` |

**Template literals** use backticks and `${...}` to insert values:

```javascript
const name = "Sachin";
const age = 21;
console.log(`My name is ${name} and I am ${age} years old.`);
```

## A.9 Arrays and Array Methods

An **array** stores multiple values in an ordered collection. Array indexing starts from **0**.

```javascript
const fruits = ["Apple", "Mango", "Banana"];
console.log(fruits[0]); // Apple

fruits[1] = "Orange"; // update an element
```

### Add and remove elements

| Method | Action |
|---|---|
| `push(value)` | Add at the end. |
| `unshift(value)` | Add at the beginning. |
| `pop()` | Remove from the end. |
| `shift()` | Remove from the beginning. |

```javascript
const fruits = ["Apple", "Mango"];
fruits.push("Grapes");      // ["Apple", "Mango", "Grapes"]
fruits.unshift("Pineapple");
fruits.pop();
fruits.shift();
```

### `slice()` vs `splice()`

| `slice()` | `splice()` |
|---|---|
| Returns a selected portion as a new array. | Adds/removes/replaces elements in the original array. |
| Does not change the original array. | Mutates the original array. |
| Example: `numbers.slice(1, 4)`. | Example: `numbers.splice(1, 2)`. |

### `map()`

Creates a new array by transforming each element.

```javascript
const numbers = [1, 2, 3, 4];
const squares = numbers.map(number => number * number);
// [1, 4, 9, 16]
```

### `filter()`

Creates a new array containing elements that pass the condition.

```javascript
const numbers = [10, 15, 20, 25, 30];
const result = numbers.filter(number => number >= 20);
// [20, 25, 30]
```

### `find()` and `findIndex()`

- `find()` returns the **first matching element**; if none matches, it returns `undefined`.
- `findIndex()` returns the index of the **first matching element**; if none matches, it returns `-1`.

```javascript
const students = [
  { id: 1, name: "Sachin" },
  { id: 2, name: "Divesh" },
  { id: 3, name: "Yogesh" }
];

const student = students.find(item => item.id === 2);
const index = students.findIndex(item => item.id === 2);
```

### `some()` and `every()`

- `some()` returns `true` if **at least one** element satisfies the condition.
- `every()` returns `true` only if **all** elements satisfy the condition.

```javascript
const numbers = [1, 3, 5, 8];
console.log(numbers.some(number => number % 2 === 0)); // true

const allEven = [2, 4, 6];
console.log(allEven.every(number => number % 2 === 0)); // true
```

### `reduce()`

`reduce()` processes array elements and combines them into a **single value** such as a sum.

```javascript
const numbers = [10, 20, 30];
const total = numbers.reduce((sum, number) => {
  return sum + number;
}, 0);

console.log(total); // 60
```

The `0` is the initial accumulator value.

### Sorting numbers

```javascript
const numbers = [30, 10, 20];

numbers.sort((a, b) => a - b); // ascending: [10, 20, 30]
numbers.sort((a, b) => b - a); // descending: [30, 20, 10]
```

**Exam traps**

- `map()` transforms each item; `filter()` selects items that pass a test.
- `find()` returns an element; `findIndex()` returns an index.
- `some()` means at least one; `every()` means all.
- `reduce()` combines multiple values into one accumulated result.
- `slice()` does not modify the original array; `splice()` does.
- Array indexes start at zero.

## A.10 Objects

An **object** stores related data as **key-value pairs**.

### Creating and accessing object properties

```javascript
const student = {
  name: "Sachin",
  age: 20,
  course: "MERN"
};

console.log(student.name);      // dot notation
console.log(student["name"]);  // bracket notation
```

### Updating, adding and deleting properties

```javascript
student.age = 27;          // update
student.city = "Agra";    // add
 delete student.city;      // delete
```

### Nested objects

```javascript
const student = {
  name: "Sachin",
  address: {
    city: "Agra",
    state: "Uttar Pradesh"
  }
};

console.log(student.address.city);
```

### Object method

A function stored as an object property is commonly called a method.

```javascript
const student = {
  name: "Sachin",
  greet() {
    console.log(`Hello ${this.name}`);
  }
};

student.greet();
```

### Object destructuring

```javascript
const student = { name: "Sachin", age: 20 };
const { name, age } = student;
```

**Renaming and default values**

```javascript
const student = { name: "Sachin" };
const { name: studentName, city = "Unknown" } = student;
```

### Array destructuring

```javascript
const numbers = [10, 20, 30];
const [first, second, third] = numbers;
```

### Spread operator

The **spread operator (`...`) expands** the values of an array or the properties of an object into a new array/object.

```javascript
const a = [1, 2, 3];
const b = [...a, 4, 5]; // [1, 2, 3, 4, 5]

const student = { name: "Rahul", age: 21 };
const updatedStudent = { ...student, city: "Agra" };
```

### Rest parameter

The **rest parameter (`...`) collects** remaining function arguments into an array. It must be the last parameter.

```javascript
function add(...numbers) {
  return numbers.reduce((sum, number) => sum + number, 0);
}

console.log(add(10, 20, 30, 40)); // 100
```

| Spread | Rest |
|---|---|
| Expands values. | Collects values. |
| Used in array/object construction and function calls. | Used in function parameter lists and destructuring patterns. |
| Example: `[...numbers, 40]` | Example: `function total(...values) {}` |

**Exam trap:** Destructuring extracts properties/elements into variables; spread expands existing elements/properties; rest collects remaining values. They use the same `...` symbol in different positions but do different jobs.

## A.11 JavaScript Modules: Import and Export

- **Modules** divide a program into separate files so each file can manage a particular responsibility.
- The handwritten notes show **named exports** and **default exports**.

**Named export**

```javascript
// math.js
export const pi = 3.14;

export function add(a, b) {
  return a + b;
}

// app.js
import { pi, add } from "./math.js";
console.log(pi);
console.log(add(99, 102));
```

**Default export**

```javascript
// greet.js
export default function greet(name) {
  return `Hello ${name}`;
}

// app.js
import myGreetFunction from "./greet.js";
console.log(myGreetFunction("Sachin"));
```

| Named export | Default export |
|---|---|
| Uses the exported name when importing (unless renamed with `as`). | Importing code chooses its local name. |
| A file can have multiple named exports. | A module has one default export. |
| Common syntax: `export const x = ...` | Common syntax: `export default ...` |

**Common mistakes from the assignment and notes**

- Reassigning a `const` variable.
- Writing a block-body arrow function without `return` when a value is needed.
- Using `+` when a template literal is requested.
- Confusing destructuring with spread.
- Writing `[numbers, 40]` when `[...numbers, 40]` is required to expand array values.
- Putting a rest parameter anywhere other than the last parameter position.
- Forgetting to export a named function before importing it from another module.
- Forgetting `break` in a `switch` case.
- Writing a loop without changing the variable used in its condition, causing an infinite loop.

### JavaScript Complete - Active Recall 1

1. **Short answer:** What are the roles of HTML, CSS and JavaScript in a webpage?
2. **Conceptual:** What is the difference between internal and external JavaScript? What does `defer` do in the notes?
3. **Short answer:** Name the seven primitive data types listed in the notes.
4. **Code concept:** What does `typeof null` return?
5. **Conceptual:** Distinguish type conversion from type coercion.

**Answer key**

1. HTML gives structure, CSS gives appearance/layout, JavaScript adds behaviour/functionality.
2. Internal JavaScript is inside a `<script>` element in the HTML file; external JavaScript is in a separate `.js` file. `defer` downloads during parsing and executes after the document is parsed.
3. String, Number, BigInt, Boolean, Undefined, Null and Symbol.
4. `"object"`.
5. Conversion is an explicit conversion requested by code; coercion is JavaScript's automatic conversion during an operation.

### JavaScript Complete - Active Recall 2

1. **Code concept:** What is the difference between `==` and `===`?
2. **Short answer:** What do `&&`, `||` and `!` mean?
3. **Conceptual:** Distinguish `break` from `continue`.
4. **Code concept:** Which loop executes its body at least once: `while` or `do...while`?
5. **Short answer:** What are the three parts of a `for` loop?

**Answer key**

1. `==` permits type conversion; `===` checks value and type strictly.
2. AND, OR and NOT.
3. `break` exits the loop; `continue` skips the current iteration.
4. `do...while`.
5. Initialization, condition and update (increment/decrement).

### JavaScript Complete - Active Recall 3

1. **Short answer:** What is a function, and why is `return` used?
2. **Code concept:** What is a default parameter?
3. **Conceptual:** Distinguish global scope, function/local scope and lexical scope.
4. **Code concept:** When can an arrow function omit the `return` keyword?

**Answer key**

1. A reusable block of code for a task; `return` sends a result to the caller.
2. A parameter value used when the caller does not provide that argument.
3. Global scope is outside functions/blocks; local/function scope is limited to a function; lexical scope allows an inner function to access its surrounding scope.
4. In an expression-body arrow function without braces, e.g. `const square = n => n * n;`.

### JavaScript Complete - Active Recall 4

1. **Short answer:** Name any four string methods from the handwritten notes.
2. **Comparison:** What is the difference between `slice()` and `splice()`?
3. **Code concept:** What do `map()` and `filter()` return?
4. **Short answer:** Distinguish `find()` and `findIndex()`.
5. **Conceptual:** What are the roles of `some()`, `every()` and `reduce()`?

**Answer key**

1. Examples: `toUpperCase()`, `toLowerCase()`, `includes()`, `startsWith()`, `endsWith()`, `indexOf()`, `slice()` or `replace()`.
2. `slice()` returns a portion without changing the original array; `splice()` mutates the original array by adding/removing/replacing elements.
3. `map()` returns a transformed array; `filter()` returns an array of elements that pass a condition.
4. `find()` returns the first matching element; `findIndex()` returns its index.
5. `some()` checks at least one, `every()` checks all, and `reduce()` combines values into one accumulated result.

### JavaScript Complete - Active Recall 5

1. **Short answer:** What is an object, and how can you access one of its properties?
2. **Code concept:** What does object destructuring do?
3. **Comparison:** Distinguish spread from rest.
4. **Short answer:** How do named exports differ from default exports?

**Answer key**

1. An object stores key-value pairs; use dot notation (`student.name`) or bracket notation (`student["name"]`).
2. It extracts property values into variables, e.g. `const { name, age } = student`.
3. Spread expands values/properties; rest collects remaining values into an array/object pattern.
4. Named exports are imported by exported name (or an alias); a default export is the module's single default value and can be imported using a chosen local name.

**Source coverage note:** The topics in Appendix A are based on the three uploaded handwritten JavaScript PDFs. The main syllabus section continues to cover the additional ES6 and asynchronous topics, including Promises and Async/Await.

---

# Final Syllabus Coverage Checklist

Use this as a last-pass checklist. The order follows the syllabus.

| Syllabus item | Status in the completed notes |
|---|---|
| Full Stack architecture | Covered |
| Client-Server architecture | Covered |
| MERN Stack overview | Covered |
| VS Code setup/purpose | Completed with supplementary explanation |
| Node.js | Covered |
| npm | Covered |
| Git workflow | Covered and expanded |
| `let` and `const` | Covered |
| Arrow functions | Covered |
| Template literals | Covered |
| Destructuring | Covered |
| Spread and Rest operators | Covered |
| Modules | Covered |
| Promises | Covered |
| Async/Await | Covered |
| React architecture | Covered |
| JSX | Covered |
| Functional components | Covered |
| Props | Covered |
| State | Covered |
| Event handling | Covered |
| Conditional rendering | Covered |
| Lists and keys | Covered |
| Forms | Covered |
| `useState` and `useEffect` | Covered |
| Component lifecycle | Covered |
| React Router / SPA | Covered |
| JavaScript fundamentals from all three handwritten PDFs | Added in Appendix A: variables, data types, operators, conditions, loops, functions, scope, strings, arrays, objects and modules |
| Fetch API | Covered |
| Axios | Completed with examples and Fetch comparison |
| Handling JSON data | Covered |
| Component-based UI design and best practices | Covered and expanded |
| Node.js File System module | Covered with file operation examples |
| HTTP module | Covered with `http.createServer()` example |
| Path module | Covered with `join`, `basename`, `dirname`, `extname` |
| Express framework | Covered |
| Project structure | Covered with folder roles and complete file-by-file Student API project |
| Routing | Covered |
| Middleware | Covered with logger/JSON/error middleware and request flow |
| RESTful API development | Covered |
| Postman | Covered |
| Error handling | Covered |
| Environment variables | Covered with `.env`, `process.env` and complete DB configuration example |
| MongoDB fundamentals | Covered |
| Collections and documents | Covered |
| CRUD operations | Covered |
| Mongoose ODM | Covered with connection, schema, model and project CRUD code |
| Schema design | Covered |
| Validation | Covered |
| Relationships and Populate | Covered |
| Aggregate functions | Covered |
| Stateful vs Stateless | Completed with comparison table |
| JWT authentication | Completed with structure, signing, verification, React request and backend middleware flow |
| Bcrypt password hashing | Completed with hash and compare examples |
| Authorization | Completed with role-check example and frontend/backend distinction |
| Protected routes | Completed with Express middleware example |
| Sessions vs cookies | Completed with comparison and Express example |
| `Set-Cookie` | Completed with header syntax and attributes |
| Connecting React with Express APIs | Covered with end-to-end flow and a complete Student API project |
| File upload | Completed with React FormData and Express/Multer examples |
| Render/Vercel deployment | Completed with preparation, configuration and testing steps |

---

## Supplementary Official References

These references were used to complete the topics that were only named or lightly mentioned in the uploaded class notes. They are included for checking current implementation details; the syllabus order and exam emphasis remain based on the uploaded syllabus.

1. **Visual Studio Code:** [Why VS Code](https://code.visualstudio.com/Docs/editor/whyvscode) - editor, IntelliSense, debugging and source-control features.
2. **Axios:** [Getting started](https://axios-http.com/docs/intro) - Promise-based requests and response data.
3. **Fetch API:** [MDN - Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) - response parsing and HTTP status checking.
4. **JWT:** [node-jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) - signing, verification and token errors.
5. **Bcrypt:** [node.bcrypt.js](https://github.com/kelektiv/node.bcrypt.js) - password hash, compare and asynchronous APIs.
6. **Express sessions:** [express-session middleware](https://expressjs.com/en/resources/middleware/session.html) - server-side session store and session cookie configuration.
7. **Cookies:** [MDN - Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) and [Express `res.cookie()`](https://expressjs.com/en/5x/api/response/#res.cookie) - response header and cookie attributes.
8. **File uploads:** [Multer middleware](https://expressjs.com/en/resources/middleware/multer/) - multipart parsing, `req.file`, limits and file filtering.
9. **Render backend:** [Deploy a Node Express app](https://render.com/docs/deploy-node-express-app) and [Environment variables](https://render.com/docs/configure-environment-variables).
10. **Vercel frontend:** [Deploy Git repositories](https://vercel.com/docs/git) and [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite).
11. **Render static frontends:** [Static sites](https://render.com/docs/static-sites) - hosting built frontend assets.
12. **Node.js built-in modules:** [File System](https://nodejs.org/api/fs.html), [Path](https://nodejs.org/api/path.html) and [HTTP](https://nodejs.org/api/http.html).
13. **Express project structure:** [Routing](https://expressjs.com/en/guide/routing.html), [Using middleware](https://expressjs.com/en/guide/using-middleware.html) and [Error handling](https://expressjs.com/en/guide/error-handling.html).
14. **Mongoose project code:** [Connections](https://mongoosejs.com/docs/connections.html), [Schemas](https://mongoosejs.com/docs/guide.html), [Models](https://mongoosejs.com/docs/models.html), [Queries](https://mongoosejs.com/docs/queries.html) and [Validation](https://mongoosejs.com/docs/validation.html).

---

## Uploaded Sources Used

The following user-provided materials form the course-content base. Supplementary official references used to complete syllabus gaps are listed in the previous section.

- `syllabus.pdf` - MCAE 0004 course syllabus and learning outcomes.
- `Assignment1.pdf` - Assignment 1 and Assignment 2 questions, including common code-correction concepts.
- `JavaScript Asynchronous Programming.docx` - synchronous/asynchronous execution, callbacks, Promises, async/await, Fetch and Promise examples.
- `js1.pdf`, `Js2.pdf`, `Js3.pdf` - handwritten JavaScript notes covering variables, `let`/`const`, template literals, arrow functions, exports/imports, arrays, objects, destructuring, spread and rest.
- `React.pdf` - React architecture, JSX, components, props, state, events, rendering, forms, hooks, lifecycle, Router and API example.
- `NODE.pdf` - backend development, Node.js, npm, modules, `fs`, `path`, HTTP, Express, routes, middleware, REST APIs, Postman, error handling, environment variables and project structure.
- `MongoDB.pdf` - MongoDB fundamentals, CRUD, Mongoose, schema, validation, references, populate and aggregation.

**Files deliberately not expanded into extra revision topics:** the uploaded HTML/CSS notes and mid-term paper contain material outside the stated syllabus order. They were not used to add unrelated topics.
