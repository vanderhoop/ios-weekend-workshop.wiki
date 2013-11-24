![UIViewController Subclass with .xib](http://alfiehanssen.com/images/ios-workshop/xib-creation.png)

![PopularMediaViewController File](http://alfiehanssen.com/images/ios-workshop/popular-media-vc-file.png)

Instantiate and add your `UIViewController` subclass to the view hierarchy:

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    
    // Override point for customization after application launch.
    
    PopularMediaViewController *vc = [[PopularMediaViewController alloc] initWithNibName:@"PopularMediaViewController" bundle:nil];
    vc.view.backgroundColor = [UIColor orangeColor];
    // UINavigationController *nc = [[UINavigationController alloc] initWithRootViewController:vc];
    [self.window setRootViewController:vc];
    
    self.window.backgroundColor = [UIColor whiteColor];
    [self.window makeKeyAndVisible];
    return YES;
}
```

A blank `UIViewController` subclass:

```objc
@interface PopularMediaViewController ()

@end

@implementation PopularMediaViewController

- (id)initWithNibName:(NSString *)nibNameOrNil bundle:(NSBundle *)nibBundleOrNil
{
    self = [super initWithNibName:nibNameOrNil bundle:nibBundleOrNil];
    if (self) {
        // Custom initialization
    }
    return self;
}

- (void)viewDidLoad
{
    [super viewDidLoad];
    // Do any additional setup after loading the view.
}

- (void)didReceiveMemoryWarning
{
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

@end
```

UINavigationController [Class Reference](https://developer.apple.com/Library/ios/documentation/UIKit/Reference/UINavigationController_Class/Reference/Reference.html)
