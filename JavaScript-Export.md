```JavaScript
export { name1, name2, nameN };
export { variable1 as name1, variable2 as name2 };
export let name1, name2, nameN;
export let name1 = "Foo"; // also var, const

export default expression;
export default function () {  } // also class, function*
export default function name1() { } // also class, function*
export { name1 as default };
```

Source: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

Since there are multiple default exports, this code is not valid. Thus the graph may also be incorrect.

![Import AST and scopes](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.png)

[PDF](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.pdf) 
[DOT](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot)
