Codemodel-Rifle should be able to process not only files, but multiple related JavaScript files (modules) connected with ECMAScript 6's import and export statements. We need to connect the separate ASG's into one ASG containing all modules' contents in one GlobalScope.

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