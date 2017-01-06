```c++
unicons::convert
```

### Header

```c++
#include <unicode_traits.hpp>
```

### Synopsis
```c++
template <class InputIt,class OutputIt>
std::pair<uni_errc,InputIt> convert(InputIt first, InputIt last, OutputIt target, 
                                    conv_flags flags = conv_flags::strict) 
```
Converts the characters in the range, defined by [first, last), to another range beginning at d_first.

Parameter|Description
------------------------------------|------------------------------
first, last | [Input iterators](http://en.cppreference.com/w/cpp/concept/InputIterator) that demarcate the range of values to convert. The element type may be any integral type, signed or unsigned, with size in bits of 8, 16 or 32. 
target     | [Output iterator](http://en.cppreference.com/w/cpp/concept/OutputIterator) to the beginning of the target range. The element type may be any integral type, signed or unsigned, with size in bits of 8, 16 or 32. 
flags       | Manages whether validation is `strict` or `lenient`.

### Return value

An [std::pair](http://en.cppreference.com/w/cpp/utility/pair) that contains a [uni_errc](uni_errc) error code and an iterator that points to the source element where conversion stopped. 