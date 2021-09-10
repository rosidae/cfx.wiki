# cfx::list

list thing

functions
* list(std::vector\<std::string\> l) - initializes the list that shows when calling cfx::list.show()
  * l: an std::vector containing strings of options
* show(std::string m, std::string sep = "|>") - shows the box
  * m: the message to show
  * sep: separator between the message and user input
   * returns an integral value of which's value is the index selected by the user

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