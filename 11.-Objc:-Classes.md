Create a new `NSObject` subclass named `Tree`:

![Create a New Class](http://alfiehanssen.com/images/ios-workshop/new-class.png)

![New Class Info](http://alfiehanssen.com/images/ios-workshop/new-class-name.png)

![Your New Class](http://alfiehanssen.com/images/ios-workshop/new-class-navigator.png)

Any class that we create will take advantage of [inheritance](http://bit.ly/bHJn5D). 

[NSObject Class Ref](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/Reference/Reference.html)

###The Interface File

In `Tree.h`:

```objc
@interface Tree : NSObject

@property (nonatomic, strong) NSString *species;
@property (nonatomic, assign) int age;

- (id)initWithSpecies:(NSString *)species age:(int)age;

- (void)printInfo;

@end
```

###The Implementation File

In `Tree.m`:

```objc
@implementation Tree

- (id)initWithSpecies:(NSString *)species age:(int)age
{
    self = [super init];
    if (self) {
        self.species = species;
        self.age = age;
    }
    return self;
}

- (void)printInfo
{
    NSLog(@"This %@ tree is %i years old.", self.species, self.age);
}

@end
```
