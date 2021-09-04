# cfx::input

input thing

functions
* input(std::string m, std::string sep = "|>")
  * m: the message
  * sep: separator between the message and input

```cpp
// example
#include <cfx.h>
#include <string>

int main() {
    cfx::input i = cfx::input();
    std::string input = i.get("enter message");
    std::cout << "\n" << input;
    return 0;
}
```

[showcase](https://i.gyazo.com/366d39c4af767e1b8039719e08aa1cb2.mp4)