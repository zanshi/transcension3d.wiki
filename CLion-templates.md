# CLion Hackz

## Header and source templates

Go to:
Preferences/Editor/File and Code Templates

Change these files:

**_C++ Class Header_**
```c++
#parse("C File Header.h")
#pragma once

namespace sw {

    class ${NAME} {
    
    };

}
```

**_C Header File_**
```c++
#parse("C File Header.h")

#pragma once

namespace sw {

}
```