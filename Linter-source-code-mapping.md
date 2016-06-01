Below is a list of all supported rules of the vscode poshi extension Linter.

The code format is: [po-type-prefix]-[linter-type-code]-[serial-number]

**po-type-prefix**
* g: general
* t: testcase
* m: macro
* f: function
* p: path

**linter-type-code**
* 1: error
* 2: warning
* 3: hint


## General
The general rules for **all** poshi source files.

| Code  | Rule |
| :------- | ------- |
|g-1-1|use self close tag with no child tags|
|g-1-2|no new line before the first child tag|
|g-1-3|no new line after the last child tag|

## Function
The rules only for **.function** source files.

| Code  | Rule |
| :------- | ------- |


## Macro
The rules only for **.macro** source files.

| Code  | Rule |
| :------- | ------- |
|m-1-1|lower camel case for command name|
|m-2-1|the order of command name|


## Testcase
The rules only for **.testcase** source files.

| Code  | Rule |
| :------- | ------- |
|t-1-1|upper camel case for command name|
|t-2-1|the order of command name|