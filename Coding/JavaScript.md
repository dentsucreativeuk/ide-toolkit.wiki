# JavaScript (JS) coding standards
The following standards outline the requirements for production of JavaScript based in either the Browser or Node environments. Any environment specific advice will be noted.

## Consistency
 - Where practicable, remain consistent with the host code, even if it does not adhere to the below standards. It is the aim of this document for all code we produce to follow the same standard so this rule should only apply to third party libraries and very old code.
 - If you adopt a style not specified within these guidelines, remain consistent throughout that language when used within your document. Such examples of non-specified consistency are:
	- String quoting (single vs double)
	- Comma dangling, comma placement
	- Spacing within parentheses
	- Naming conventions

## Refactoring
It is not Whitespace policy to spend inordinate amounts of time refectoring old code that does not follow the standards. Code will eventually be replaced and it is not time-effective to create work consisting of purely syntactical changes.

### Exceptions
If the code requires refactoring due to a known and replicated issue, then syntax improvements can be crucial to improving the code and are welcomed.

## Spacing & indentation
All indentation **must** be with tabs. A single tab per level of indentation should be used.

Lines should be spaced sensibly with readability in mind. Individual lines **must not** have whitespace after the last visible character.

Files **do not** need to end with an empty line.

### Exceptions
If a file is using another intentation rule and was not created by our team the indentation used within the file should not be changed.


## Semicolons
Semicolons **must** be used to terminate JS statements. No exceptions.

## Broad structure
JS files **should** be segmented into components and modules. Usually a single module per motive.

### In-browser
Each file should contain an immediately invoked function expression (IIFE) which encapsulates any global variables defined.

IIFE definitions may **optionally** begin with a semicolon (`;`) in order to protect against concatenation issues.

Example of correct use:

```
!(function($, WS) {
	// your code here...
}(window.jQuery, window.WS));
```

### Node
JS files **must not** use IIFEs and can **optionally** contain globally defined variables within each file. As the scope of a single JS file within node is considered local to the module, this is a safer practice than in browsers.

Generally, unless Babel is being used to transpile the code into ES5, the CommonJS import/export syntax should be used for modules.

Examples of correct use:

**MyModule.js**

```
// MyModule.js
const moduleGlobal = 'foo';

module.exports = function() {
	let functionVariable = 'bar';

	// your code here...
};
```

**Index.js**

```
const MyModule = require('./MyModule');
```

## The use of 'use strict'
As our browser support negates compatiblity with IE browsers older than version 9, all JS code **must** use the `'use strict'` statement either within each enclosing IIFE or at the top of each file in the case of Node modules.

## Objects
Objects **should** be created in one of two styles:

```
// multi-line style:
let objectname = {
	property: 'value',
	property2: 'value'
};
```

```
// single-line style (for shorter datasets)
let objectname = { prop1: true, prop2: false };
```

If an object exceeds the line length requirements, it **must** be converted into a multi-line style syntax.

In all cases, property names **should not** contain quotes unless the name is reserved or would otherwise be syntactically invalid.

## Arrays

## Functions and function invocations

## Blocks and bracing

## Chaining

## Variable declaration

## Naming conventions

### Variables

### Object properties and keys

### Modules

## Commenting

## Equality operators

## Strings

## Iterating with `for`