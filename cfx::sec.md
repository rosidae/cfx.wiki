# cfx::sec
## section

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