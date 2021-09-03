# cfx::sec

section thing

functions
* body(std::string body)
  * body: the content
 adds a new line to show
* show(std::string title, dye::R<std::string> (*f)(std::string)
  * title: the title
  * f: color.h dye::* function
 shows the section

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::sec cs = cfx::sec();
    cs.body("hello guys");
    cs.body("this is amazing");
    cs.body("test 123 123");
    cs.body("fdjklsajfl;dsafa");
    cs.show("title", c_info);
    return 0;
}
```

![image](https://i.gyazo.com/df3f025a04316c66567ef24f112d4957.png)