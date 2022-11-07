Prefer single export statement over multiple export declarations (on the functions)
* keeps the exports in one place at the end of the file, rather than having to scan the module to determine what is exported
* e.g. `export { fn1, fn2, ... }`