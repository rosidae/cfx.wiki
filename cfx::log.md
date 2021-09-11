# cfx::log

logger

functions
* log(std::string t, dye::R\<std::string\> (*f)(std::string)) - adds a new line for showing
   * t: tag
   * f: color.h dye::* function
* show(std::string text) - shows the box
   * text: the text to log

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::log logger = cfx::log("our logger", c_blue);
    logger.show("hello");
    return 0;
}
```

![image](https://i.gyazo.com/e7e710e66819b3f302907416d1b3c85d.png)