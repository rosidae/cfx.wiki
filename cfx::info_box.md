# cfx::info_box

info box thing

functions
* body(std::string body) - adds a new line for showing
  * body: the content
* show(std::string title, dye::R<std::string> (*f)(std::string), int hpadding = 2) - shows the section
  * title: the title
  * f: color.h dye::* function
  * hpaddding: the horizontal padding

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::info_box ibox = cfx::info_box();
    ibox.body("lorem ipsum dolor sit amet");
    ibox.body("idk the rest");
    ibox.show("fdsaofdsap", cb_blue);
    return 0;
}
```

![image](https://i.gyazo.com/e6f9a125307999378e4ec0135ec387d3.png)