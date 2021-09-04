# cfx::sec

box thing

functions
* body(std::string body) - adds a new line for showing
  * body: the content
* show(dye::R\<std::string\> (*f)(std::string), int hpadding = 2) - shows the box
  * f: color.h dye::* function
  * hpadding: horizontal padding 

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::box cs = cfx::box();
    cs.body("hello guys");
    cs.body("this is amazing");
    cs.body("test 123 123");
    cs.body("fdjklsajfl;dsafa");
    cs.show(cb_dark_grey);
    return 0;
}
```

![image](https://i.gyazo.com/11daff2a20a5720002d54d5d7ab2c964.png)