```
class Container{  
   public:  
      virtual double& operator[](int) =0; // pure virtual function   
      virtual int size() const = 0; // const member function   
      virtual ~Container(){} // destructor  
   }; 
```

Here the "virtual" means that it can be defined later. This class has all functions virtual and hence termed as abstract class
