This page contains the TypeScript Coding Standard document for the JU Forum project.

## TypeScript Coding Standard

You can download the coding standard document from the link below:

[📄 Download TypeScript Coding Standard (PDF)](Coding_Standard.pdf)
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TypeScript Coding Standard</h1>
<p>This document defines the TypeScript coding standard for this project. All developers must follow these rules to ensure code that is consistent, readable, and maintainable. The rules are enforced automatically through ESLint with <code>typescript-eslint</code>.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#1-naming-conventions">1. Naming Conventions</a>
<ul>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#11-variables-and-functions">1.1 Variables and Functions</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#12-constants">1.2 Constants</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#13-classes-interfaces-enums-and-type-aliases">1.3 Classes, Interfaces, Enums, and Type Aliases</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#14-private-members">1.4 Private Members</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#15-boolean-variables">1.5 Boolean Variables</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#16-file-names">1.6 File Names</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#2-type-safety">2. Type Safety</a>
<ul>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#21-always-specify-types">2.1 Always Specify Types</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#3-variable-declaration">3. Variable Declaration</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#4-layout-conventions">4. Layout Conventions</a>
<ul>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#41-indentation">4.1 Indentation</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#42-line-length">4.2 Line Length</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#43-semicolons">4.3 Semicolons</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#44-braces">4.4 Braces</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#45-spacing">4.5 Spacing</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#46-blank-lines">4.6 Blank Lines</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#47-quotes-and-template-literals">4.7 Quotes and Template Literals</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#5-member-order">5. Member Order</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#6-comments">6. Comments</a>
<ul>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#61-single-line-comments">6.1 Single-line Comments</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#62-multi-line-comments">6.2 Multi-line Comments</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#63-jsdoc-comments">6.3 JSDoc Comments</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#7-function-design">7. Function Design</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#8-error-handling">8. Error Handling</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#9-equality">9. Equality</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#10-imports">10. Imports</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#standard-to-reference-mapping">Standard-to-Reference Mapping</a></li>
<li><a href="https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#references">References</a></li>
</ul>
<hr>
<h2>1. Naming Conventions</h2>
<h3>1.1 Variables and Functions</h3>
<blockquote>
<p>Use camelCase for all variable and function names. Function names must start with a verb to clearly define the action being performed.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/naming-convention</code>, <code>camelcase</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">let userName = 'JohnDoe';
let itemCount = 0;

function getUserData() {
  // function body
}
function calculateTotal() {
  // function body
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">let UserName = 'JohnDoe';   // uppercase
let item_count = 0;         // underscore

function get_user_data() {
  // underscore style
}
function Data() {
  // no verb
}
</code></pre>
<h3>1.2 Constants</h3>
<blockquote>
<p>Use UPPERCASE with underscores for application-wide constant values. This clearly distinguishes constants from regular variables.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/naming-convention</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">const MAX_RETRY = 3;
const API_URL = 'https://api.example.com';
const MAX_LIMIT = 100;
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">const MaxLimit = 100;       // not uppercase
const apiUrl = 'https://api.example.com';
                            // not uppercase
</code></pre>
<h3>1.3 Classes, Interfaces, Enums, and Type Aliases</h3>
<blockquote>
<p>All class names, interface names, enums, and type aliases must use PascalCase. This visually differentiates types from values.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>new-cap</code>, <code>@typescript-eslint/naming-convention</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">class UserProfile {}
interface StudentInfo {}
enum UserRole {}
type StudentID = number;
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">class userProfile {}     // lowercase start
interface student_info {}// underscore
enum userRole {}         // camelCase
type studentId = number; // camelCase
</code></pre>
<h3>1.4 Private Members</h3>
<blockquote>
<p>Prefix private variables and methods with an underscore (<code>_</code>). This immediately signals to other developers that a member is internal and should not be accessed externally.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>no-underscore-dangle</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">class User {
  constructor() {
    this._password = 'secret';
  }
  _validatePassword() {
    // private method
  }
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">class User {
  constructor() {
    this.password = 'secret'; // missing _
  }
  validatePassword() {
    // missing _
  }
}
</code></pre>
<h3>1.5 Boolean Variables</h3>
<blockquote>
<p>Boolean variable names must start with <code>is</code>, <code>has</code>, or <code>should</code>. This makes the purpose immediately clear and reads like a natural question.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/naming-convention</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">let isActive = true;
let hasPermission = false;
let shouldRefresh = true;
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">let active = true;      // no prefix
let permission = false; // ambiguous
let a = true;            // meaningless
</code></pre>
<h3>1.6 File Names</h3>
<blockquote>
<p>File names must use kebab-case. Each file should contain one major class or module.</p>
</blockquote>
<p>✅ <strong>Do</strong></p>
<pre><code>student.service.ts
student.controller.ts
user-profile.model.ts
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code>StudentService.ts    // PascalCase
student_service.ts   // snake_case
studentservice.ts    // no separation
</code></pre>
<hr>
<h2>2. Type Safety</h2>
<h3>2.1 Always Specify Types</h3>
<blockquote>
<p>Always specify types for function parameters and return values. Avoid using <code>any</code>. Use <code>unknown</code> when the type is uncertain.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/no-explicit-any</code>, <code>@typescript-eslint/explicit-function-return-type</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">function add(a: number, b: number): number {
  return a + b;
}

let value: unknown;
const name: string = "Alice";
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">function add(a: any, b: any) {
  return a + b;
}

let value: any;  // avoid any
const name = "Alice"; // ok if obvious
</code></pre>
<hr>
<h2>3. Variable Declaration</h2>
<blockquote>
<p>Prefer <code>const</code>. Use <code>let</code> only when reassignment is required. Never use <code>var</code>.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>prefer-const</code>, <code>no-var</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">const taxRate = 0.15;  // never changes

let count = 0;         // will be reassigned
count++;
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">var taxRate = 0.15;    // function-scoped

var count = 0;         // avoid var
count++;
</code></pre>
<hr>
<h2>4. Layout Conventions</h2>
<h3>4.1 Indentation</h3>
<blockquote>
<p>Use exactly 2 spaces for indentation. Never mix tabs and spaces. Never use 4 spaces.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>indent</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">function fetchData() {
  if (true) {
    console.log('2 spaces');
  }
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">function fetchData() {
    if (true) {
        console.log('4 spaces');
    }
}
</code></pre>
<h3>4.2 Line Length</h3>
<blockquote>
<p>Limit all lines to a maximum of 100 characters. Break long lines at logical points.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>max-len</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">const userData = fetchUserData(
  userId,
  includeAddress,
  includePreferences
);
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">const userData = fetchUserData(userId, includeAddress, includePreferences, additionalParam);
</code></pre>
<h3>4.3 Semicolons</h3>
<blockquote>
<p>Always end statements with semicolons. This prevents Automatic Semicolon Insertion (ASI) issues.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>semi</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">let total = 0;

function calculate(): void {
  // function body
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">let total = 0  // missing semicolon

function calculate(): void {
  // function body
}  // missing semicolon
</code></pre>
<h3>4.4 Braces</h3>
<blockquote>
<p>Place the opening brace on the same line as the statement. Always use braces, even for single-line blocks.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>brace-style</code>, <code>curly</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">for (let i = 0; i &lt; 5; i++) {
  console.log(i);
}

if (isValid) {
  proceed();
} else {
  halt();
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">function sayHello(name: string)
{
  console.log(name);
}

if (isValid) proceed();
</code></pre>
<h3>4.5 Spacing</h3>
<blockquote>
<p>Place spaces around all operators (<code>+</code>, <code>-</code>, <code>=</code>, <code>===</code>, etc.) and after commas in function arguments and arrays.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>space-infix-ops</code>, <code>comma-spacing</code>, <code>key-spacing</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">let sum = a + b;

function multiply(x: number, y: number) {
  return x * y;
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">let sum=a+b;  // no spaces

function multiply(x:number,y:number){
  return x*y;
}
</code></pre>
<h3>4.6 Blank Lines</h3>
<blockquote>
<p>Always enforce a blank line between code blocks. Files must end with a newline character.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>newline-after-var</code>, <code>eol-last</code>, <code>padding-line-between-statements</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">function init() {
  // init code
}

function start() {
  // start code
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">function init() {
  // init code
}
function start() {
  // no blank line
  // start code
}
</code></pre>
<h3>4.7 Quotes and Template Literals</h3>
<blockquote>
<p>Use single quotes for strings. Use template literals (backticks) for string interpolation.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>quotes</code>, <code>prefer-template</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">const name = 'Alice';
const message = `Hello ${name}`;
const path = 'user/profile';
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">const name = "Alice";        // double quotes
const msg = "Hello " + name; // concatenation
const path = `user/profile`; // unnecessary
</code></pre>
<hr>
<h2>5. Member Order</h2>
<p><strong>ESLint Rule:</strong> <code>eslint-plugin-sort-class-members</code></p>
<p>Class members must appear in the following order: static properties, instance properties, constructor, static methods, public methods, private methods.</p>
<pre><code class="language-typescript">class User {
  // 1. Static properties
  static maxUsers = 100;

  // 2. Instance properties
  name: string;
  age: number;

  // 3. Constructor
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  // 4. Static methods
  static getMaxUsers(): number {
    return User.maxUsers;
  }

  // 5. Public methods
  getName(): string {
    return this.name;
  }

  // 6. Private methods
  _calculateScore(): number {
    // private logic
    return 0;
  }
}
</code></pre>
<hr>
<h2>6. Comments</h2>
<h3>6.1 Single-line Comments</h3>
<blockquote>
<p>Use <code>//</code> for short, descriptive notes. Always place a single space after <code>//</code>. Place the comment above the code it refers to.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>spaced-comment</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">// Initialize the application
initApp();

// Fetch user data from API
getUserData();
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">//Initialize the app  // no space after //
initApp();

  initApp(); // Initialize  // inline only
</code></pre>
<h3>6.2 Multi-line Comments</h3>
<blockquote>
<p>Use <code>/* */</code> for detailed explanations. Each line inside must start with <code>*</code> aligned to the opening asterisk.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>multiline-comment-style</code>, <code>spaced-comment</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">/*
 * This function processes user input
 * and returns the result.
 * Handles edge cases and data integrity.
 */
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">/*
This comment has no asterisks.
Missing alignment.
*/
</code></pre>
<h3>6.3 JSDoc Comments</h3>
<blockquote>
<p>Use JSDoc comments for all exported functions, methods, classes, and interfaces. Always document parameters and return values.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>eslint-plugin-jsdoc</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">/**
 * Calculates the area of a rectangle.
 *
 * @param {number} width - Rectangle width.
 * @param {number} height - Rectangle height.
 * @returns {number} The area of the rectangle.
 */
function calculateArea(
  width: number,
  height: number
): number {
  return width * height;
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">/**
 * Calculates the area.
 * Missing @param and @returns.
 */
function calculateArea(
  width: number,
  height: number
): number {
  return width * height;
}
</code></pre>
<hr>
<h2>7. Function Design</h2>
<blockquote>
<p>Keep functions small and focused. A function should do one thing only. Use arrow functions for callbacks.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>max-lines-per-function</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">const activeStudents = list.filter(student =&gt; student.isActive);

function getUserFullName(user: User): string {
  return `${user.firstName} ${user.lastName}`;
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">function processUser(user: User) {
  // validates, saves, sends email, logs -- too much!
}
</code></pre>
<hr>
<h2>8. Error Handling</h2>
<blockquote>
<p>Use try/catch only for genuinely exceptional situations. Always handle or rethrow caught errors. Do not swallow errors silently.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/no-throw-literal</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">try {
  const data = await fetchData();
  processData(data);
} catch (error: unknown) {
  console.error("Failed:", error);
  throw error;  // rethrow if needed
}
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">try {
  processData();
} catch {

}
</code></pre>
<hr>
<h2>9. Equality</h2>
<blockquote>
<p>Always use strict equality operators (<code>===</code> and <code>!==</code>). Never use <code>==</code> or <code>!=</code> as they allow type coercion and produce unexpected results.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>eqeqeq</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">if (value === 10) { }
if (name !== '') { }
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">if (value == 10) { }   // type coercion!
if (name != '') { }    // avoid !=
</code></pre>
<hr>
<h2>10. Imports</h2>
<blockquote>
<p>Use ES Module imports. Group imports: external libraries first, then internal modules. Remove all unused imports.</p>
</blockquote>
<p><strong>ESLint Rule:</strong> <code>@typescript-eslint/no-unused-vars</code>, <code>import/order</code></p>
<p>✅ <strong>Do</strong></p>
<pre><code class="language-typescript">import fs from 'fs';
import path from 'path';

import { Student } from './student.model';
import { UserService } from './user.service';
</code></pre>
<p>❌ <strong>Don't</strong></p>
<pre><code class="language-typescript">import fs from 'fs';    // if not used
import { Student } from './student.model';
import path from 'path';  // wrong group order
</code></pre>
<hr>
<h2>Standard-to-Reference Mapping</h2>

Coding Standard | Main Reference
-- | --
camelCase naming | Microsoft TypeScript Handbook + Google Style Guide
PascalCase (Class, Interface, Enum) | Microsoft TypeScript Handbook
UPPER_SNAKE_CASE constants | Google TypeScript Style Guide
Boolean prefix (is, has, should) | Google TypeScript Style Guide
kebab-case filename | Google TypeScript Style Guide
Explicit Types | Microsoft TypeScript Handbook
Avoid any | typescript-eslint (no-explicit-any)
const instead of let | Airbnb Style Guide + ESLint (prefer-const)
Never use var | Airbnb Style Guide + ESLint (no-var)
2-space indentation | Google Style Guide + Airbnb Style Guide
Max 100 characters | Google Style Guide
Semicolons | Microsoft Coding Guidelines + Airbnb Style Guide
Curly braces always | Google Style Guide + Airbnb Style Guide
Spaces around operators | Google Style Guide
Blank line between blocks | Airbnb Style Guide
Single quotes | Airbnb Style Guide
Template literals | Airbnb Style Guide
Member order | ESLint Plugin (sort-class-members)
Single-line comments | Google Style Guide
Multi-line comments | Google Style Guide
JSDoc comments | TypeScript Handbook + ESLint JSDoc
Small functions | Airbnb Style Guide
Arrow functions for callbacks | Airbnb Style Guide
Error handling | Microsoft TypeScript Handbook
Strict equality (===) | Airbnb Style Guide + JavaScript Standard Style
Import order | Airbnb Style Guide + ESLint Import Plugin


<hr>
<h2>References</h2>
<ol>
<li>Microsoft TypeScript Handbook</li>
<li>Microsoft TypeScript Coding Guidelines</li>
<li>Google TypeScript Style Guide</li>
<li>typescript-eslint Documentation</li>
<li>Airbnb JavaScript Style Guide</li>
<li>JavaScript Standard Style (standardjs.com)</li>
</ol>
<hr>
<p><em>TypeScript Coding Standard • Enforced via ESLint</em></p></body></html><!--EndFragment-->
</body>
</html># TypeScript Coding Standard

This document defines the TypeScript coding standard for this project. All developers must follow these rules to ensure code that is consistent, readable, and maintainable. The rules are enforced automatically through ESLint with `typescript-eslint`.

## Table of Contents

- [[1. Naming Conventions](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#1-naming-conventions)](#1-naming-conventions)
  - [[1.1 Variables and Functions](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#11-variables-and-functions)](#11-variables-and-functions)
  - [[1.2 Constants](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#12-constants)](#12-constants)
  - [[1.3 Classes, Interfaces, Enums, and Type Aliases](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#13-classes-interfaces-enums-and-type-aliases)](#13-classes-interfaces-enums-and-type-aliases)
  - [[1.4 Private Members](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#14-private-members)](#14-private-members)
  - [[1.5 Boolean Variables](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#15-boolean-variables)](#15-boolean-variables)
  - [[1.6 File Names](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#16-file-names)](#16-file-names)
- [[2. Type Safety](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#2-type-safety)](#2-type-safety)
  - [[2.1 Always Specify Types](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#21-always-specify-types)](#21-always-specify-types)
- [[3. Variable Declaration](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#3-variable-declaration)](#3-variable-declaration)
- [[4. Layout Conventions](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#4-layout-conventions)](#4-layout-conventions)
  - [[4.1 Indentation](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#41-indentation)](#41-indentation)
  - [[4.2 Line Length](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#42-line-length)](#42-line-length)
  - [[4.3 Semicolons](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#43-semicolons)](#43-semicolons)
  - [[4.4 Braces](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#44-braces)](#44-braces)
  - [[4.5 Spacing](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#45-spacing)](#45-spacing)
  - [[4.6 Blank Lines](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#46-blank-lines)](#46-blank-lines)
  - [[4.7 Quotes and Template Literals](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#47-quotes-and-template-literals)](#47-quotes-and-template-literals)
- [[5. Member Order](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#5-member-order)](#5-member-order)
- [[6. Comments](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#6-comments)](#6-comments)
  - [[6.1 Single-line Comments](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#61-single-line-comments)](#61-single-line-comments)
  - [[6.2 Multi-line Comments](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#62-multi-line-comments)](#62-multi-line-comments)
  - [[6.3 JSDoc Comments](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#63-jsdoc-comments)](#63-jsdoc-comments)
- [[7. Function Design](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#7-function-design)](#7-function-design)
- [[8. Error Handling](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#8-error-handling)](#8-error-handling)
- [[9. Equality](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#9-equality)](#9-equality)
- [[10. Imports](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#10-imports)](#10-imports)
- [[Standard-to-Reference Mapping](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#standard-to-reference-mapping)](#standard-to-reference-mapping)
- [[References](https://claude.ai/chat/d38c2b26-c74b-4276-aebc-1633d757e143#references)](#references)

---

## 1. Naming Conventions

### 1.1 Variables and Functions

> Use camelCase for all variable and function names. Function names must start with a verb to clearly define the action being performed.

**ESLint Rule:** `@typescript-eslint/naming-convention`, `camelcase`

✅ **Do**
```typescript
let userName = 'JohnDoe';
let itemCount = 0;

function getUserData() {
  // function body
}
function calculateTotal() {
  // function body
}
```

❌ **Don't**
```typescript
let UserName = 'JohnDoe';   // uppercase
let item_count = 0;         // underscore

function get_user_data() {
  // underscore style
}
function Data() {
  // no verb
}
```

### 1.2 Constants

> Use UPPERCASE with underscores for application-wide constant values. This clearly distinguishes constants from regular variables.

**ESLint Rule:** `@typescript-eslint/naming-convention`

✅ **Do**
```typescript
const MAX_RETRY = 3;
const API_URL = 'https://api.example.com';
const MAX_LIMIT = 100;
```

❌ **Don't**
```typescript
const MaxLimit = 100;       // not uppercase
const apiUrl = 'https://api.example.com';
                            // not uppercase
```

### 1.3 Classes, Interfaces, Enums, and Type Aliases

> All class names, interface names, enums, and type aliases must use PascalCase. This visually differentiates types from values.

**ESLint Rule:** `new-cap`, `@typescript-eslint/naming-convention`

✅ **Do**
```typescript
class UserProfile {}
interface StudentInfo {}
enum UserRole {}
type StudentID = number;
```

❌ **Don't**
```typescript
class userProfile {}     // lowercase start
interface student_info {}// underscore
enum userRole {}         // camelCase
type studentId = number; // camelCase
```

### 1.4 Private Members

> Prefix private variables and methods with an underscore (`_`). This immediately signals to other developers that a member is internal and should not be accessed externally.

**ESLint Rule:** `no-underscore-dangle`

✅ **Do**
```typescript
class User {
  constructor() {
    this._password = 'secret';
  }
  _validatePassword() {
    // private method
  }
}
```

❌ **Don't**
```typescript
class User {
  constructor() {
    this.password = 'secret'; // missing _
  }
  validatePassword() {
    // missing _
  }
}
```

### 1.5 Boolean Variables

> Boolean variable names must start with `is`, `has`, or `should`. This makes the purpose immediately clear and reads like a natural question.

**ESLint Rule:** `@typescript-eslint/naming-convention`

✅ **Do**
```typescript
let isActive = true;
let hasPermission = false;
let shouldRefresh = true;
```

❌ **Don't**
```typescript
let active = true;      // no prefix
let permission = false; // ambiguous
let a = true;            // meaningless
```

### 1.6 File Names

> File names must use kebab-case. Each file should contain one major class or module.

✅ **Do**
```
student.service.ts
student.controller.ts
user-profile.model.ts
```

❌ **Don't**
```
StudentService.ts    // PascalCase
student_service.ts   // snake_case
studentservice.ts    // no separation
```

---

## 2. Type Safety

### 2.1 Always Specify Types

> Always specify types for function parameters and return values. Avoid using `any`. Use `unknown` when the type is uncertain.

**ESLint Rule:** `@typescript-eslint/no-explicit-any`, `@typescript-eslint/explicit-function-return-type`

✅ **Do**
```typescript
function add(a: number, b: number): number {
  return a + b;
}

let value: unknown;
const name: string = "Alice";
```

❌ **Don't**
```typescript
function add(a: any, b: any) {
  return a + b;
}

let value: any;  // avoid any
const name = "Alice"; // ok if obvious
```

---

## 3. Variable Declaration

> Prefer `const`. Use `let` only when reassignment is required. Never use `var`.

**ESLint Rule:** `prefer-const`, `no-var`

✅ **Do**
```typescript
const taxRate = 0.15;  // never changes

let count = 0;         // will be reassigned
count++;
```

❌ **Don't**
```typescript
var taxRate = 0.15;    // function-scoped

var count = 0;         // avoid var
count++;
```

---

## 4. Layout Conventions

### 4.1 Indentation

> Use exactly 2 spaces for indentation. Never mix tabs and spaces. Never use 4 spaces.

**ESLint Rule:** `indent`

✅ **Do**
```typescript
function fetchData() {
  if (true) {
    console.log('2 spaces');
  }
}
```

❌ **Don't**
```typescript
function fetchData() {
    if (true) {
        console.log('4 spaces');
    }
}
```

### 4.2 Line Length

> Limit all lines to a maximum of 100 characters. Break long lines at logical points.

**ESLint Rule:** `max-len`

✅ **Do**
```typescript
const userData = fetchUserData(
  userId,
  includeAddress,
  includePreferences
);
```

❌ **Don't**
```typescript
const userData = fetchUserData(userId, includeAddress, includePreferences, additionalParam);
```

### 4.3 Semicolons

> Always end statements with semicolons. This prevents Automatic Semicolon Insertion (ASI) issues.

**ESLint Rule:** `semi`

✅ **Do**
```typescript
let total = 0;

function calculate(): void {
  // function body
}
```

❌ **Don't**
```typescript
let total = 0  // missing semicolon

function calculate(): void {
  // function body
}  // missing semicolon
```

### 4.4 Braces

> Place the opening brace on the same line as the statement. Always use braces, even for single-line blocks.

**ESLint Rule:** `brace-style`, `curly`

✅ **Do**
```typescript
for (let i = 0; i < 5; i++) {
  console.log(i);
}

if (isValid) {
  proceed();
} else {
  halt();
}
```

❌ **Don't**
```typescript
function sayHello(name: string)
{
  console.log(name);
}

if (isValid) proceed();
```

### 4.5 Spacing

> Place spaces around all operators (`+`, `-`, `=`, `===`, etc.) and after commas in function arguments and arrays.

**ESLint Rule:** `space-infix-ops`, `comma-spacing`, `key-spacing`

✅ **Do**
```typescript
let sum = a + b;

function multiply(x: number, y: number) {
  return x * y;
}
```

❌ **Don't**
```typescript
let sum=a+b;  // no spaces

function multiply(x:number,y:number){
  return x*y;
}
```

### 4.6 Blank Lines

> Always enforce a blank line between code blocks. Files must end with a newline character.

**ESLint Rule:** `newline-after-var`, `eol-last`, `padding-line-between-statements`

✅ **Do**
```typescript
function init() {
  // init code
}

function start() {
  // start code
}
```

❌ **Don't**
```typescript
function init() {
  // init code
}
function start() {
  // no blank line
  // start code
}
```

### 4.7 Quotes and Template Literals

> Use single quotes for strings. Use template literals (backticks) for string interpolation.

**ESLint Rule:** `quotes`, `prefer-template`

✅ **Do**
```typescript
const name = 'Alice';
const message = `Hello ${name}`;
const path = 'user/profile';
```

❌ **Don't**
```typescript
const name = "Alice";        // double quotes
const msg = "Hello " + name; // concatenation
const path = `user/profile`; // unnecessary
```

---

## 5. Member Order

**ESLint Rule:** `eslint-plugin-sort-class-members`

Class members must appear in the following order: static properties, instance properties, constructor, static methods, public methods, private methods.

```typescript
class User {
  // 1. Static properties
  static maxUsers = 100;

  // 2. Instance properties
  name: string;
  age: number;

  // 3. Constructor
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  // 4. Static methods
  static getMaxUsers(): number {
    return User.maxUsers;
  }

  // 5. Public methods
  getName(): string {
    return this.name;
  }

  // 6. Private methods
  _calculateScore(): number {
    // private logic
    return 0;
  }
}
```

---

## 6. Comments

### 6.1 Single-line Comments

> Use `//` for short, descriptive notes. Always place a single space after `//`. Place the comment above the code it refers to.

**ESLint Rule:** `spaced-comment`

✅ **Do**
```typescript
// Initialize the application
initApp();

// Fetch user data from API
getUserData();
```

❌ **Don't**
```typescript
//Initialize the app  // no space after //
initApp();

  initApp(); // Initialize  // inline only
```

### 6.2 Multi-line Comments

> Use `/* */` for detailed explanations. Each line inside must start with `*` aligned to the opening asterisk.

**ESLint Rule:** `multiline-comment-style`, `spaced-comment`

✅ **Do**
```typescript
/*
 * This function processes user input
 * and returns the result.
 * Handles edge cases and data integrity.
 */
```

❌ **Don't**
```typescript
/*
This comment has no asterisks.
Missing alignment.
*/
```

### 6.3 JSDoc Comments

> Use JSDoc comments for all exported functions, methods, classes, and interfaces. Always document parameters and return values.

**ESLint Rule:** `eslint-plugin-jsdoc`

✅ **Do**
```typescript
/**
 * Calculates the area of a rectangle.
 *
 * @param {number} width - Rectangle width.
 * @param {number} height - Rectangle height.
 * @returns {number} The area of the rectangle.
 */
function calculateArea(
  width: number,
  height: number
): number {
  return width * height;
}
```

❌ **Don't**
```typescript
/**
 * Calculates the area.
 * Missing @param and @returns.
 */
function calculateArea(
  width: number,
  height: number
): number {
  return width * height;
}
```

---

## 7. Function Design

> Keep functions small and focused. A function should do one thing only. Use arrow functions for callbacks.

**ESLint Rule:** `max-lines-per-function`

✅ **Do**
```typescript
const activeStudents = list.filter(student => student.isActive);

function getUserFullName(user: User): string {
  return `${user.firstName} ${user.lastName}`;
}
```

❌ **Don't**
```typescript
function processUser(user: User) {
  // validates, saves, sends email, logs -- too much!
}
```

---

## 8. Error Handling

> Use try/catch only for genuinely exceptional situations. Always handle or rethrow caught errors. Do not swallow errors silently.

**ESLint Rule:** `@typescript-eslint/no-throw-literal`

✅ **Do**
```typescript
try {
  const data = await fetchData();
  processData(data);
} catch (error: unknown) {
  console.error("Failed:", error);
  throw error;  // rethrow if needed
}
```

❌ **Don't**
```typescript
try {
  processData();
} catch {

}
```

---

## 9. Equality

> Always use strict equality operators (`===` and `!==`). Never use `==` or `!=` as they allow type coercion and produce unexpected results.

**ESLint Rule:** `eqeqeq`

✅ **Do**
```typescript
if (value === 10) { }
if (name !== '') { }
```

❌ **Don't**
```typescript
if (value == 10) { }   // type coercion!
if (name != '') { }    // avoid !=
```

---

## 10. Imports

> Use ES Module imports. Group imports: external libraries first, then internal modules. Remove all unused imports.

**ESLint Rule:** `@typescript-eslint/no-unused-vars`, `import/order`

✅ **Do**
```typescript
import fs from 'fs';
import path from 'path';

import { Student } from './student.model';
import { UserService } from './user.service';
```

❌ **Don't**
```typescript
import fs from 'fs';    // if not used
import { Student } from './student.model';
import path from 'path';  // wrong group order
```

---

## Standard-to-Reference Mapping

| Coding Standard | Main Reference |
|---|---|
| camelCase naming | Microsoft TypeScript Handbook + Google Style Guide |
| PascalCase (Class, Interface, Enum) | Microsoft TypeScript Handbook |
| UPPER_SNAKE_CASE constants | Google TypeScript Style Guide |
| Boolean prefix (is, has, should) | Google TypeScript Style Guide |
| kebab-case filename | Google TypeScript Style Guide |
| Explicit Types | Microsoft TypeScript Handbook |
| Avoid any | typescript-eslint (no-explicit-any) |
| const instead of let | Airbnb Style Guide + ESLint (prefer-const) |
| Never use var | Airbnb Style Guide + ESLint (no-var) |
| 2-space indentation | Google Style Guide + Airbnb Style Guide |
| Max 100 characters | Google Style Guide |
| Semicolons | Microsoft Coding Guidelines + Airbnb Style Guide |
| Curly braces always | Google Style Guide + Airbnb Style Guide |
| Spaces around operators | Google Style Guide |
| Blank line between blocks | Airbnb Style Guide |
| Single quotes | Airbnb Style Guide |
| Template literals | Airbnb Style Guide |
| Member order | ESLint Plugin (sort-class-members) |
| Single-line comments | Google Style Guide |
| Multi-line comments | Google Style Guide |
| JSDoc comments | TypeScript Handbook + ESLint JSDoc |
| Small functions | Airbnb Style Guide |
| Arrow functions for callbacks | Airbnb Style Guide |
| Error handling | Microsoft TypeScript Handbook |
| Strict equality (===) | Airbnb Style Guide + JavaScript Standard Style |
| Import order | Airbnb Style Guide + ESLint Import Plugin |

---

## References

1. Microsoft TypeScript Handbook
2. Microsoft TypeScript Coding Guidelines
3. Google TypeScript Style Guide
4. typescript-eslint Documentation
5. Airbnb JavaScript Style Guide
6. JavaScript Standard Style (standardjs.com)

---

*TypeScript Coding Standard &bull; Enforced via ESLint*

