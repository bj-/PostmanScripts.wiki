# Installation
Becouse grpc methods doesn't support common code - js code should be placed in each request : (

т.е. В начале скрипта указать вызовы, следом содержимое файла [After Responce (script).js](https://github.com/bj-/PostmanScripts/blob/main/After%20Responce%20(script).js)

Пример


`test("status", "ERROR", "eql")`

`test("errorMessage", "Some Message", "eql")`

`basictests()`

`// ============== Functions ===============`

`function getContentType()`

`{`

`...`

# Usage

# Examples