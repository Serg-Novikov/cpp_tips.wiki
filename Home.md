# cpp_tips (notes)

## view boolean values on output
```(cpp)
#include <iomanip>
...
cout << boolalpha;
cout << true << endl;
...
```

## view names from macros
```
#define MAC(x)\
   #x << "=" << x
```

## view file name and line number
```
__LINE__
__FILE__
```

## multiline macros
```
#define MAC(x)    { \
   #x << "=" << x   \
}
```