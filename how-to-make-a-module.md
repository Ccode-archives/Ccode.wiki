# how to start
Ccode module are used by the import command.  
Set up your project structure like:
```
module_name
-|
 |_module_name.js
 |
 |_com.txt
```
Put your functions in `module_name.js` then list them in `com.txt` with one extra newline at the end.
## example
module.js contents:
```javascript
function test() {
    console.log("hello_world");
}
function test_func() {
    console.log("test");
}
```
com.txt contents:
```
test
test_func

```
# Warning
> Don't import any commands in module files and try to use unique names for functions.