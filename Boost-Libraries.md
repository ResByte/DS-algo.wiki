Boost Libs are one of the most efficient libraries created for c++. Once mastered, they can improve the code efficiency to large extent. Here are some of the libs that I find relevant or have used before.

## Smart Pointers
These are used to make memory allocation more efficient and avoid leaks. In C++ built in pointers, unless you call delete[], the pointers won't be deleted on their own. While, [Boost.SmartPointers](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/smart_ptr.htm) do this by automatically deleting the object after an appropriate time. There are 6 different types of smart pointers classes:
* [Scoped Pointer](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/scoped_ptr.htm)
* [Scoped array](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/scoped_array.htm)
* [Shared Pointer](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/shared_ptr.htm)
* [Shared Array](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/shared_array.htm)
* [Weak Pointer](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/weak_ptr.htm)
* [Intrusive Pointer](http://www.boost.org/doc/libs/1_60_0/libs/smart_ptr/intrusive_ptr.html)

 

