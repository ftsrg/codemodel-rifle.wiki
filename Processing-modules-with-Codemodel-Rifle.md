# Processing modules with Codemodel-Rifle

Codemodel-Rifle should be able to process multiple related JavaScript files (modules) connected with ECMAScript 6's import and export statements. We need to connect the distinct ASG's into one ASG containing all related (connected) modules' contents. This is done via Cypher queries after synchronising a code repository into Codemodel-Rifle.

## AST-/ASG-indifferent import-export cases

We distinguish different import-export [*syntaxes*](https://github.com/FTSRG/codemodel-rifle/wiki/About-ECMAScript-6-modules) from different import-export *cases*. We do not care about the syntax, we are only interested in the AST- (and thus ASG-) representation of a certain case. The individual cases are detailed below. Within a case, all syntaxes are ASG-indifferent.

### Export cases

These names are used in the code consistently.

* **exportAlias**

Known issue of Shift parser: at `export { name1 as default }`, `name1` gets exported as a named export with the name `default`.

```JavaScript
export { name1 as exportedName1 };
export { name1 as exportedName1, name2 as exportedName2, … };
export { name1 as default, … };
```

* **exportDeclaration**

Generators are represented as functions in the ASG with the `FunctionDeclaration` node's property `isGenerator` set to `true`. At simple functions, `isGenerator` is set to `false`.

```JavaScript
export let name1;
export let name1, name2, …;
export var name1;
export var name1, name2, …;
export let name1 = …;
export let name1 = …, name2 = …, …;
export var name1 = …;
export var name1 = …, name2 = …, …;
export const name1 = …;
export const name1 = …, name2 = …, …;
export function name1(…) { … };
export function* name1(…) { … };
export class name1 { … }
```

* **exportDefaultDeclaration**

Generators are represented as functions in the ASG with the `FunctionDeclaration` node's property `isGenerator` set to `true`. At simple functions, `isGenerator` is set to `false`.

```JavaScript
export default function name1(…) { … };
export default function* name1(…) { … };
export default class name1 { … }
```

* **exportDefaultName**

```JavaScript
export default name1;
```

* **exportName**

```JavaScript
export { name1 };
export { name1, name2, … };
```

---

* **exportDefaultClass** (not supported)

*Currently not supported.*

```JavaScript
export default class { … }
```

* **exportDefaultExpression** (not supported)

*Currently not supported.*

```JavaScript
export default expression;
```

* **exportDefaultFunction** (not supported)

*Currently not supported.*

Generators are represented as functions in the ASG with the `FunctionDeclaration` node's property `isGenerator` set to `true`. At simple functions, `isGenerator` is set to `false`.

```JavaScript
export default function (…) { … }
export default function* (…) { … }
```

* **exportExpression** (not supported)

*Not supported: expressions can not be imported.*

```JavaScript
export expression;
```

* **reexportAlias** (not supported)

*Currently not supported.*

```JavaScript
export { import1 as importedName1, import2 as importedName2, … } from …;
```

* **reexportName** (not supported)

*Currently not supported.*

```JavaScript
export { name1, name2, … } from … ;
export { import1 as importedName1, import2 as importedName2, … } from …;
```

* **reexportNamespace** (not supported)

*Currently not supported.*

```JavaScript
export * from … ;
```

### Import cases

These names are used in the code consistently.

* **importAlias**

```JavaScript
import { name1 as importedName1, … } from "exporter";
```

* **importDefault**

```JavaScript
import defaultName from "exporter";
```

* **importName**

```JavaScript
import { name1, … } from "exporter";
```

---

* **importModule** (not supported)

*Not supported: in this case, no bindings are made between the two module. The first such import executes the imported module's body. See [here](http://exploringjs.com/es6/ch_modules.html#_importing-styles).*

```JavaScript
import "exporter";
```

* **importNamespace** (not supported)

*Currently not supported.*

```JavaScript
import * as exportedModule from "exporter";
```

## Import-export cases compatibility

Currently unsupported import-export cases are not included in the compatibility table.

| Import / Export               | importAlias | importDefault | importName |
| ----------------------------- | ----------- | ------------- | ---------- |
| exportAlias                   | ✓           | ✓             | ✓          |
| exportDeclaration             | ✓           | ✕             | ✓          |
| exportDefaultClass            | ✕           | ✓             | ✕          |
| exportDefaultClassWithName    | ✓           | ✓             | ✓          |
| exportDefaultExpression       | ✕           | ✓             | ✕          |
| exportDefaultFunction         | ✕           | ✓             | ✕          |
| exportDefaultFunctionWithName | ✓           | ✓             | ✓          |
| exportName                    | ✓           | ✕             | ✓          |

---

Since there are multiple default exports, this code is not valid. Thus the graph may also be incorrect.

![Import AST and scopes](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.png)

[PDF](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot.pdf)
[DOT](https://github.com/steindani/codemodel-rifle/wiki/img/export.dot)