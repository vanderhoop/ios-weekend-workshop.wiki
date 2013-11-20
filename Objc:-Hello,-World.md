(Note: all of the below code snippets are from the `ObjcBasics` project in this [repo](https://github.com/alfiehanssen/ios-weekend-workshop)).

Let's replicate the "Hello, World" functionality of our Command Line Tool in this iOS/Objective C project. 

![Create an Empty iOS Application](http://alfiehanssen.com/images/ios-workshop/empty-application.png)

The "Project Navigator":

![Empty Application Project Navigator](http://alfiehanssen.com/images/ios-workshop/objc-basics-project-navigator.png)

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
        NSLog(@"Hello, World!");
//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }    
}
```

```
2013-11-17 13:02:42.694 ObjcBasics[12632:a0b] Hello, World!
```
