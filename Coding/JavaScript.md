# JavaScript (JS) coding standards
The following standards outline the requirements for production of JavaScript based in either the Browser or Node environments. Any environment specific advice will be noted.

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

// single-line style (for shorter datasets)
let objectname = { prop1: true, prop2: false };
```

Arbitrary line breaks **must not** be created within the object.

```
// example of a invalid style
let objectname = { prop1: true,
	prop2: true,
	prop3: true
};
```

If an object exceeds the line length requirements, it **must** be converted into a multi-line style syntax.

In all cases, property names **should not** contain quotes unless the name is reserved or would otherwise be syntactically invalid.

## Arrays
Arrays **should** be created using the JS shorthand array notation (`[]`) and not with `new Array`.

The syntactical flow for an array should largely match objects:

```
// multi-line
let arrayname = [
	'item1',
	'item2',
	'item3'
];

// single-line
let arrayname = [1, 2, 3, 4, 5];
```

## Functions and function invocations
Functions may be defined either as named functions or as variable expressions:

```
// named function
function functionName() { // ... }

// variable expression
let functionName = function() { // ... }

// within an object:
let objectname = {
	functionName: function() {
	
	}
}
```

When using the Node environment and transpiling with Babel, arrow functions may **optionally** also be used:

```
// arrow function
var functionName = (arg) => { // .. }

// arrow function, alernative
var functionNAme = (arg) => (returned_expression)
```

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