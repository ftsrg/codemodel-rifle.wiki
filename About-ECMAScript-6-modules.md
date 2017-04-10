## Introduction

ECMAScript 6 gives us the possibility to write modular JavaScript softwares by using sort of Java-like importing.

* Introduction to ECMAScript 6 modules: [http://2ality.com/2014/09/es6-modules-final.html](http://2ality.com/2014/09/es6-modules-final.html)
* Further very good summary documentation: [http://exploringjs.com/es6/ch_modules.html](http://exploringjs.com/es6/ch_modules.html)
* Imports' grammar from ECMA International: [http://www.ecma-international.org/ecma-262/6.0/#sec-imports](http://www.ecma-international.org/ecma-262/6.0/#sec-imports)
* Exports' grammar from ECMA International: [http://www.ecma-international.org/ecma-262/6.0/#sec-exports](http://www.ecma-international.org/ecma-262/6.0/#sec-exports)

## Processing modules with Codemodel-Rifle (work currently in progress)

Codemodel-Rifle should be able to process multiple related JavaScript files (modules) connected with ECMAScript 6's import and export statements. We need to connect the separate ASG's into one ASG containing all modules' contents in one GlobalScope.

```JavaScript
export { name1, name2, …, nameN };
export { variable1 as name1, variable2 as name2, …, nameN };
export let name1, name2, …, nameN;
export var name1, name2, …, nameN;
export let name1 = …, name2 = …, …, nameN;
export var name1 = …, name2 = …, …, nameN;
export const name1 = …, name2 = …, …, nameN;

export expression;
export default expression;
export default function (…) { … }
export default class (…) { … }
export default function* (…) { … } // generator
export default function name1(…) { … }
export default class name1(…) { … }
export default function* name1(…) { … } // generator
export { name1 as default, … };
export * from …;
export { name1, name2, …, nameN } from …;
export { import1 as name1, import2 as name2, …, nameN } from …;
```

Source: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

Since there are multiple default exports, this code is not valid. Thus the graph may also be incorrect.

![Import AST and scopes](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.png)

[PDF](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.pdf) 
[DOT](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot)