---
name: "TypeScript / JavaScript Mastery"
description: "Deep research on TypeScript types, generics, utility types, and JavaScript fundamentals for interview prep"
---

# TypeScript / JavaScript Mastery

## Official Documentation

- [TypeScript Handbook (Official)](https://www.typescriptlang.org/docs/)
  - [The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
  - [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
  - [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
  - [Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
  - [Object Types](https://www.typescriptlang.org/docs/handbook/2/object-types.html)
  - [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
  - [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
  - [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
  - [Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html)
  - [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)
  - [TypeScript for JavaScript Programmers (5-min intro)](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
- [TypeScript GitHub Repository](https://github.com/microsoft/TypeScript)
- [TypeScript Playground (interactive)](https://www.typescriptlang.org/play)

## Free Books & Deep Dives

### TypeScript Deep Dive (Basarat Ali Syed)
- **The definitive free TypeScript book** — highly recommended
- [Read online](https://basarat.gitbook.io/typescript)
- [GitHub source](https://github.com/basarat/typescript-book)
- [PDF via archive.org](https://archive.org/details/typescript)
- [PDF via freecomputerbooks.com](https://freecomputerbooks.com/TypeScript-Deep-Dive.html)

### You Don't Know JS (Kyle Simpson)
Free online editions for JavaScript fundamentals:
- [Scope & Closures (2nd Edition) — read free](https://github.com/getify/You-Dont-Know-JS)
- [this & Object Prototypes](https://github.com/getify/You-Dont-Know-JS)
- [Async & Performance](https://github.com/getify/You-Dont-Know-JS)
- [First Edition (free online)](https://ydkj-doc.vercel.app/)
- [Leanpub (paid, supports author)](https://leanpub.com/ydkjsy-scope-closures)

### Additional Free Resources
- [Effective TypeScript (Josh Goldberg)](https://effective-ts.org/) — sample chapters and articles
- [TypeScript Express (free course)](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)

## Interview Questions & Practice

### Comprehensive Question Lists
- [30 Frontend Interview Questions — TypeScript (DEV Community)](https://dev.to/m_midas/30-frontend-interview-questions-typescript-12c2)
- [GitHub: TypeScript Interview Questions + Answers (aershov24)](https://github.com/aershov24/typescript-interview-questions)
- [GitHub: TypeScript Interview Q&A (Devinterview-io)](https://github.com/Devinterview-io/typescript-interview-questions)
- [InterviewBit: Top TypeScript Interview Questions](https://www.interviewbit.com/typescript-interview-questions/)
- [GeeksforGeeks: 50+ TypeScript Interview Questions](https://www.geeksforgeeks.org/typescript/typescript-interview-questions/)
- [arc.dev: 20 TypeScript Interview Questions](https://arc.dev/talent-blog/typescript-interview-questions/)
- [GreatFrontend: TypeScript Interview Questions](https://www.greatfrontend.com/questions/typescript-interview-questions)
- [Simplilearn: 50 TypeScript Interview Questions](https://www.simplilearn.com/tutorials/typescript-tutorial/typescript-interview-questions)
- [Edureka: Top 50 TypeScript Interview Questions](https://www.edureka.co/blog/interview-questions/typescript-interview-questions/)
- [FrontendInterviewQuestions.medium.com: Top TypeScript Q&A](https://frontendinterviewquestions.medium.com/top-typescript-interview-questions-and-answers-2023-6489b689b5a4)

### JavaScript Interview Questions
- [ExplainThis: JavaScript Interview Guide](https://www.explainthis.io/en/swe/javascript)
- [CodingInterview.com: JS Questions & Answers](https://www.codinginterview.com/guide/javascript-coding-interview-questions-and-answers/)
- [Playcode: JavaScript Technical Interview Guide 2026](https://playcode.io/blog/javascript-technical-interview-guide)
- [DEV Community: Advanced JS Topics & Questions](https://dev.to/harshsanas/mastering-advanced-javascript-key-topics-and-interview-questions-3m7i)
- [Codefinity: Top 50 JS Interview Questions](https://codefinity.com/blog/Top-50-Must-Know-JavaScript-Interview-Questions)
- [WeCreateProblems: 100+ JS Interview Questions](https://www.wecreateproblems.com/interview-questions/javascript-interview-questions)
- [GreatFrontend: What is a closure and how/why use one](https://www.greatfrontend.com/questions/quiz/what-is-a-closure-and-how-why-would-you-use-one)

## Topics Reference

### Types & Interfaces
- Primitive types: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`
- Object types: interfaces vs type aliases
- Arrays: `string[]`, `Array<string>`, tuples `[string, number]`
- Unions: `string | number`, literal types
- keyof, typeof, indexed access types
- [Official: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [Official: Object Types](https://www.typescriptlang.org/docs/handbook/2/object-types.html)

### Generics
- Generic functions: `<T>(arg: T) => T`
- Generic constraints: `T extends SomeType`
- Conditional types: `T extends U ? A : B`
- Generic utilities: `Partial<T>`, `Pick<T, K>`, `Omit<T, K>`
- Inference with `infer` keyword
- [Official: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [Official: Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [DigitalOcean: How to Use Generics in TypeScript](https://www.digitalocean.com/community/tutorials/how-to-use-generics-in-typescript)

### Utility Types
- `Partial<T>` — make all properties optional
- `Required<T>` — make all properties required
- `Pick<T, K>` — select subset of properties
- `Omit<T, K>` — remove properties
- `Record<K, V>` — create object type with keys/values
- `ReturnType<T>` — extract function return type
- `Parameters<T>` — extract function parameters
- `Exclude<T, U>`, `Extract<T, U>`
- `NonNullable<T>`, `Awaited<T>`
- [Official: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

### Type Guards & Narrowing
- `typeof`, `instanceof`, `in`
- Custom type guards: `function isString(x: any): x is string`
- Predicate functions, discriminant properties
- Assertion functions, assertion signatures
- [Official: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)

### Modules (ES Modules)
- `import` / `export` syntax (named, default, re-exports)
- `export type`, `import type`
- Ambient modules, declaration merging
- [Official: Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)

### JavaScript: Closures & Scope
- Lexical vs dynamic scope
- Hoisting with `var`, `function` declarations
- `let`/`const` block scoping, TDZ
- Closure definition and common patterns (module revealing, callbacks, closures in loops)
- [YDKJS: Scope & Closures (free)](https://github.com/getify/You-Dont-Know-JS)
- [DEV Community: How Scope & Closures Work Together](https://dev.to/igadii/how-closures-and-scope-work-together-in-javascript-a-classic-interview-question-explained-2j9o)

### JavaScript: Async/Await
- Promises: `new Promise()`, `.then()`, `.catch()`, `.finally()`
- `async`/`await` syntax, error handling
- `Promise.all()`, `Promise.race()`, `Promise.allSettled()`
- Event loop, microtasks vs macrotasks
- [YDKJS: Async & Performance (free)](https://github.com/getify/You-Dont-Know-JS)
- [DEV Community: Event Loop explanation](https://dev.to/harshsanas/mastering-advanced-javascript-key-topics-and-interview-questions-3m7i)

### JavaScript: `this` Keyword
- `this` binding rules: default, implicit, explicit, `new`
- `.call()`, `.apply()`, `.bind()`
- Arrow functions and lexical `this`
- [YDKJS: this & Object Prototypes (free)](https://github.com/getify/You-Dont-Know-JS)

### JavaScript: Prototypes
- Prototype chain, `[[Prototype]]`
- `Object.create()`, `.prototype`, `__proto__`
- Classical inheritance vs prototypal inheritance
- Constructor functions, ES6 `class`
- `instanceof`, `hasOwnProperty`
- [YDKJS: this & Object Prototypes (free)](https://github.com/getify/You-Dont-Know-JS)

## Advanced TypeScript Patterns

- [DEV Community: TypeScript Expert Revision Handbook](https://dev.to/anmshpndy/typescript-expert-revision-handbook-466f)
- [TeachMeIDEA: Advanced TypeScript Utility Types & Generics](https://teachmeidea.com/advanced-typescript-types-and-generics-utility-types-explained/)
- [DigitalOcean: Conditional Types with NestedOmit](https://www.digitalocean.com/community/tutorials/how-to-use-generics-in-typescript)
- [Official: Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)
- [Official: Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)

## GitHub Repos with TypeScript Examples

- [basarat/typescript-book](https://github.com/basarat/typescript-book) — the TypeScript Deep Dive book source
- [aershov24/typescript-interview-questions](https://github.com/aershov24/typescript-interview-questions) — interview prep
- [Devinterview-io/typescript-interview-questions](https://github.com/Devinterview-io/typescript-interview-questions) — interview Q&A
- [microsoft/TypeScript](https://github.com/microsoft/TypeScript) — official compiler
- [getify/You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS) — JS deep dive books (free)

## Key Interview Questions to Practice

1. What's the difference between `type` and `interface` in TypeScript?
2. How do generics work? Show an example with constraints.
3. Explain `Partial`, `Pick`, `Omit`, `Record` — implement one from scratch.
4. What is the `keyof` operator and how do you use it?
5. How does `infer` work in conditional types?
6. What is a closure in JavaScript? Why does `var` in a loop cause issues and how does `let` fix it?
7. Explain the JavaScript event loop, call stack, and microtasks.
8. How does `this` binding work in arrow functions vs regular functions?
9. How do prototypes work? What's the difference between `__proto__` and `.prototype`?
10. How would you type a React component with props?
11. What is the difference between `unknown` and `any`?
12. Explain covariance vs contravariance in TypeScript.