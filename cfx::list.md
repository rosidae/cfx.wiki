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
    std::vector<std::string> l;
    l.push_back("selection 1");
    l.push_back("selection 2");
    l.push_back("selection 3");
    cfx::list in = cfx::list(l);
    std::cout << l[in.show("enter thing")];
    return 0;
}
```

(flashing warning idk why it did that)
[showcase](https://i.gyazo.com/d435ba6b2f522b99f6db1bac2577397b.mp4)