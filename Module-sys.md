Built-in module ```sys``` is modelled after NodeJS primitives.

To get reference to sys module use:

```
import * as sys from "@sys"; // '@' is mandatory

```

All methods in the sys module follow NodeJS calling convention with the only exception - callbacks are not used - functions return promises instead so use them in async functions, like:
```
const p = new sys.Pipe();

async function connect() {
  await p.connect('fooapp');
  console.log(`Connected to ${p.getpeername()}`);   
  ...
}
```
### ```fs``` namespace - file system

* fs.open
* fs.stat
* fs.lstat
* fs.realpath
* fs.unlink
* fs.rename
* fs.mkdtemp
* fs.mkstemp
* fs.rmdir
* fs.copyfile
* fs.readdir
* fs.readFile

