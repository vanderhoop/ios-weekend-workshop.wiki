We're going to build a small App, optimized for 3.5" and 4" iPhones, that downloads, displays and allows users to browse "popular media" from Instagram. We'll use Objective-C and select Apple APIs. The UI will look something like this:

![WorkshopApp](http://alfiehanssen.com/images/ios-workshop/workshop-app.png)

###AppDelegate

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
        return UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

Run the application.

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    
    // Override point for customization after application launch.
        
    self.window.backgroundColor = [UIColor magentaColor];
    [self.window makeKeyAndVisible];
    return YES;
}
```

Run the application, note the new `backgroundColor`. 