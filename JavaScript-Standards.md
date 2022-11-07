## Modules

Prefer single export statement over multiple export declarations (on the functions)
* keeps the exports in one place at the end of the file, rather than having to scan the module to determine what is exported
* e.g. 

```
# preferred
export { fn1, fn2, ... }

# instead of
export function fn1() { ... } 

export function fn2() { ... } 

...

```