Memory Leak is a term used for not deleting an object even though it is no longer required. 

An example:
```cpp
void setLog(const Foo& foo, const Bar& bar)
{
    File* file = new File("/path/to/File", File::append);
    foo.setLogFile(file);
    bar.setLogFile(file);
}
```
In the above example, the *file is not deleted automatically. If the foo deletes the pointer, bar will show invalid logfile. User has to be very careful while deleting and there are higher chances of making a mistake. 

In these cases, SmartPointers can be used to increase the efficiency. 
```cpp
void setLog(const Foo& foo, const Bar& bar)
{
    shared_ptr<File> file = new File("/path/to/file",File::append);
    foo.setLogFile(file);
    bar.setLogFile(file);
}
```
In the above example, once all the references to file are dereferenced then the file(smartPtr) will be deleted automatically.
 
