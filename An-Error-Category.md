
```objc
NSLog(@"error! %@", dictionary);
```

We don't have an `NSError` object here, but we should so let's create one. 

We'll use an objc [Category](https://developer.apple.com/library/ios/documentation/cocoa/conceptual/ProgrammingWithObjectiveC/CustomizingExistingClasses/CustomizingExistingClasses.html)

Replace the above line with:

```objc
error = [NSError errorFromResponse:dictionary];
NSLog(error.localizedDescription);
```

Note the compiler error. 