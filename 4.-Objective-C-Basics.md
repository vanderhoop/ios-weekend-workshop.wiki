###Objective C's Roots

What is an object? What is a C `struct`? What would we do without them?

```c
struct Tree {
    int age;
    float height;
    float trunkDiameter;
    float canopyDiameter;
}; // Height and diameters expressed in meters, age in years

int main(int argc, char * argv[])
{
    struct Tree tree;
    tree.age = 5;
    tree.height = 10.75f;
    tree.trunkDiameter = 0.5f;
    tree.canopyDiameter = 5.0f;
    
    printf("The tree is %.2f meters high and %i years old.\n", tree.height, tree.age);
    
    return 0;
}
```

Note: this code snippet is from the `CommandTool` project in this [repo](https://github.com/alfiehanssen/ios-weekend-workshop).

###Hello, Objective C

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

###Variables and Data Types

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
        
        NSString *name = @"Alfie";
        int age = 34;
        float height = 6 + 4.0f/12;
        
        NSLog(@"My name is %@. I am %i years old. I am %.2f feet tall.", name, age, height);
        
//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }    
}
```

```
2013-11-17 14:41:37.515 ObjcBasics[13163:a0b] My name is Alfie. I am 34 years old. I am 6.33 feet tall.
```

###Conditionals

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
            
        BOOL hasPrettyLongName = NO;
        
        if ([name length] > 10) {
            hasPrettyLongName = YES;
        } else {
            hasPrettyLongName = NO;
        }
        
        NSLog(@"Is my name pretty long? %i (%i characters)", hasPrettyLongName, [name length]);

//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }    
}
```

```
2013-11-17 14:41:37.519 ObjcBasics[13163:a0b] Is my name pretty long? 0 (5 characters)
```

###Loops 

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
 
        NSArray *numbers = @[@10, @20, @25, @100];
        
        float sum = 0.0f;
        
        for (int i = 0; i < [numbers count]; i++) {
            NSNumber *number = numbers[i];
            sum = sum + [number intValue];
        }
        
        float average = sum / [numbers count]; // Should be 38.75

        NSLog(@"average = %.2f", average);

//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

[NSArray Class Reference](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSArray_Class/NSArray.html)

```
2013-11-17 14:41:37.520 ObjcBasics[13163:a0b] average = 38.75
```

###Dictionaries 

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
 
        NSDictionary *myInfo = @{@"name":@"Alfie",
                               @"age":@34,
                               @"height":@6.33};

        NSArray *allKeys = [myInfo allKeys];
        
        // Create a for loop that loops through allKeys
        // With each iteration of the loop, print the key:value pair
        // You can access the value using the NSDictionary instance method "valueForKey:"
        // Your code here:
        // ...

        
//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

[NSDictionary Class Ref](https://developer.apple.com/library/mac/documentation/cocoa/reference/foundation/classes/nsdictionary_class/Reference/Reference.html)

```
2013-11-17 14:41:37.520 ObjcBasics[13163:a0b] age : 34
2013-11-17 14:41:37.521 ObjcBasics[13163:a0b] name : Alfie
2013-11-17 14:41:37.521 ObjcBasics[13163:a0b] height : 6.33
```

###Creating a class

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

###Instances

```objc
        // ...

        Tree *pineTree = [[Tree alloc] initWithSpecies:@"Pine" age:3];
        Tree *dogwoodTree = [[Tree alloc] initWithSpecies:@"Dogwood" age:35];
        Tree *japaneseMapleTree = [[Tree alloc] initWithSpecies:@"Japanese Maple" age:41];
    
        [pineTree printInfo];
        [dogwoodTree printInfo];
        [japaneseMapleTree printInfo];
    
        NSLog(@"\nSpecies: %@, Age: %i", dogwoodTree.species, dogwoodTree.age);

//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

```
2013-11-17 15:19:30.111 ObjcBasics[13414:a0b] This Pine tree is 3 years old.
2013-11-17 15:19:30.112 ObjcBasics[13414:a0b] This Dogwood tree is 35 years old.
2013-11-17 15:19:30.112 ObjcBasics[13414:a0b] This Japanese Maple tree is 41 years old.
2013-11-17 15:19:32.076 ObjcBasics[13414:a0b] Species: Dogwood, Age: 35
```