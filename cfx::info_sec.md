# cfx::info_box

info box thing

functions
* body(std::string body) - adds a new line for showing
  * body: the content
* show(std::string title, dye::R\<std::string\> (*f)(std::string) - shows the info box
  * title: the title
  * f: color.h dye::* function

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::info_box ibox = cfx::info_box();
    ibox.body("lorem ipsum dolor sit amet");
    ibox.body("idk the rest");
    ibox.show("title", c_blue);
    return 0;
}
```

![image](https://i.gyazo.com/c89129155275ecc47dd09d7d301c5fdc.png)