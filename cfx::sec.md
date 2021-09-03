# cfx::sec

section thing

arguments
* std::string body - the body content
* std::string title - the title content
* dye::R\<std::string\> (*f)(std::string) - the color.h function for color

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::sec("hello world", "title", sc_white);
    return 0;
}
```

![image](https://i.gyazo.com/184a53563f613a4735466bd0cd5d7460.png)