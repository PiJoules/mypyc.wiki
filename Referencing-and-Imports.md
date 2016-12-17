## Referencing
All periods in python representing calling a method or referenceing an object in another object will be replaced by pointer dereferencing.

Example:
```py
myobj.method(arg)
```
compiles to
```c
myobj->method(myobj, arg)
```

```py
module.class.property.method(arg)
```
compiles to
```c
module->class->property->method(module->class->property, arg)
```

### Imports
Imports will be replace by `include` macros where only the top level import is included, but the package itself is represented with nested header and source files where the header files are constantly edited to expose whatever is represented by the import statement.

#### Modules
Modules are whole .c files exposed with a corresponding .h file. The header exposes a module object. When importing, the import is replaced with an include of this header which is prefixed with "module_" and postfixed with ".h"

```py
import mod
mod.object.method(a)
```
compiles to
```c
#include <module_mod.h>
mod->object->method(mod->object, a)

//where module_mod.h contains an object called `mod` that contains all objects declared in it.
```


#### Packages
Packages just have the root level of the package imported, represented as "package_{package_name}.h". Depending on what modules are imported as python determines what the package object inside this header exposes.

```py
import pack.nested_pack.mod
pack.nested_pack.mod.obj.method(arg)
```
compiles to
```c
#include <package_pack.h>
pack->nested_pack->mod->obj->method(pack->nested_pack->nod->obj, arg)

//where package_pack.h exposes the nested_pack object in "pack/nested_pack.h" where nested_pack exposes the mod object in "pack/nested_pack/mod.h" which in turn only exposes `obj`.
```


#### Import From
This exposes any nested object, packages, or modules by spelling out the full path in the include macro.

```py
from mod import obj
obj.method(arg)
```
compiles to
```c
#include <mod/obj.h>
obj->method(obj, arg)

```py
from pack.mod import obj
obj.method(arg)
```
compiles to
```c
#include <pack/mod/obj.h>
obj->method(obj, arg)
```
```py
from pack import mod
mod.obj.method(arg)
```
compiles to
```c
#include <pack/mod.h>
mod->obj->method(mod->obj, arg)
```


### Relative Imports
Imports starting with . or .. represent relative imports in which case, the include macro will use double quotes instead of triangle brackets.

```py
from .mod import obj
obj.method(arg)
```
compiles to
```c
#include "./mod/obj.h"
obj->method(obj, arg)

```py
from .pack.mod import obj
obj.method(arg)
```
compiles to
```c
#include "./pack/mod/obj.h"
obj->method(obj, arg)
```
```py
from .pack import mod
pack.obj.method(arg)
```
compiles to
```c
#include "./pack/mod.h"
mod->obj->method(mod->obj, arg)
```
```py
from ..pack import mod
mod.obj.method(arg)
```
compiles to
```c
#include "../pack/mod.h"
mod->obj->method(mod->obj, arg)
```


### Import As
Rules are same as the previously defined import rules, but a new object is created of the same type that is renamed to the `as` target.


```py
from mod import obj as obj2
obj2.method(arg)
```
compiles to
```c
#include <mod/obj.h>
obj_type obj2 = obj;
obj2->method(obj2, arg)
```
```py
from pack.mod import obj as obj2
obj2.method(arg)
```
compiles to
```c
#include <pack/mod/obj.h>
obj_type obj2 = obj;
obj2->method(obj2, arg)
```
```py
import pack.nested_pack.mod as mod2
mod2.obj.method(arg)
```
compiles to
```c
#include <package_pack.h>
mod_type mod2 = pack->nested_pack->mod;
mod2->obj->method(pack->nested_pack->nod->obj, arg)
```