first off. this library requires the user to be using a MONOSPACED FONT.
if not the library is useless and will break.

# example code:

```cpp
#include <cfx.h>
#include <string>

int main() {
    cfx::info_box info_box = cfx::info_box();
    cfx::sec sec = cfx::sec();
    cfx::box box = cfx::box();
    info_box.body("lorem ipsum dolor sit amet");
    info_box.body("idk the rest");
    info_box.show("lorem ipsum", c_info, 2);
    sec.body("lorem ipsum dolor sit amet");
    sec.body("idk the rest");
    sec.show("lorem ipsum", c_info);
    box.body("lorem ipsum dolor sit amet");
    box.body("idk the rest");
    box.show(cb_dark_grey, 5);
    return 0;
}
```

should display 

![image](https://i.gyazo.com/6cfbd554eecfbc307a191f0aad2b328f.png)