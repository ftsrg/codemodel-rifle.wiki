# Import
```JavaScript
import { doStuff } from "export";

doStuff();
```

# Export
```JavaScript
export default function doStuff() {}
```

# Graph
![Import AST and scopes](https://github.com/steindani/codemodel-rifle/wiki/img/merge.dot.png)

[.png](https://github.com/steindani/codemodel-rifle/wiki/img/merge.dot.png) 
[.pdf](https://github.com/steindani/codemodel-rifle/wiki/img/merge.dot.pdf) 
[.dot](https://github.com/steindani/codemodel-rifle/wiki/img/merge.dot)

# Notes
 * It's easy to see that there are 2 separate AST+Scope graphs with only one connection.
 * Both of these graphs would contain one `BindingIdentifier` node with a name of `doStuff`.
 * If these are not merged export-time (and they should not be), I only need to merge these nodes based on various rules. See:
   * [https://hacks.mozilla.org/2015/08/es6-in-depth-modules/](https://hacks.mozilla.org/2015/08/es6-in-depth-modules/)
   * [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
   * [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
 * For some reason these two nodes are already merged together. I've used the same `GraphIterator` instance, so if these two were the same `Object`s in Java, they are represented by the same node in the graph. *With the static parsing function in Shift this should not happen.*
