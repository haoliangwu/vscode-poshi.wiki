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
|g-1-4|space as delimiter in self closed tag|
|g-1-5|pure line check|
|g-2-1|invalid attrs check|
|g-2-2|invalid tags check|

## Function
The rules only for **.function** source files.

| Code  | Rule |
| :------- | ------- |


## Macro
The rules only for **.macro** source files.

| Code  | Rule |
| :------- | ------- |
|m-1-1|should be lower camel case for command name|
|m-2-1|has CP/PG limit|
|m-2-2|[pre defined action](https://github.com/haoliangwu/vscode-poshi/blob/dev/metrics/definedActions.json) check|
|m-3-1|has method limit|
|m-3-2|has action limit|



## Testcase
The rules only for **.testcase** source files.

| Code  | Rule |
| :------- | ------- |
|t-1-1|upper camel case for command name|