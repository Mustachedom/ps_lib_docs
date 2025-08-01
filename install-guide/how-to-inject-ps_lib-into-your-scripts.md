# How to inject ps\_lib into your scripts

Well this one is easy. Like unbelievably easy.\
\
Add this to any shared file in the script you want to use ps\_lib in \


```
ps = exports.ps_lib:init()
```

Thats it. If you send it in shared, it will give the client the client side data and the server the server side data.
