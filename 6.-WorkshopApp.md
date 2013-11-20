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

###UIViewController

From the [View Controller Programming Guide](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007457): 

"View controllers are a vital link between an app’s data and its visual appearance. Whenever an iOS app displays a user interface, the displayed content is managed by a view controller or a group of view controllers coordinating with each other. Therefore, view controllers provide the skeletal framework on which you build your apps."

```objc
    // Override point for customization after application launch.
    
    UIViewController *vc = [[UIViewController alloc] init];
    vc.view.backgroundColor = [UIColor orangeColor];
    [self.window setRootViewController:vc];

    [self.window makeKeyAndVisible];
    return YES;
```

"You rarely instantiate UIViewController objects directly. Instead, you instantiate subclasses of the UIViewController class based on the specific task each subclass performs."

[UIViewController Class Ref](https://developer.apple.com/LIBRARY/IOS/documentation/UIKit/Reference/UIViewController_Class/Reference/Reference.html)

![UIViewController Subclass with .xib](http://alfiehanssen.com/images/ios-workshop/xib-creation.png)

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    
    // Override point for customization after application launch.
    
    PopularMediaViewController *vc = [[PopularMediaViewController alloc] initWithNibName:@"PopularMediaViewController" bundle:nil];
    UINavigationController *nc = [[UINavigationController alloc] initWithRootViewController:vc];
    [self.window setRootViewController:nc];
    
    self.window.backgroundColor = [UIColor whiteColor];
    [self.window makeKeyAndVisible];
    return YES;
}
```

UINavigationController [Class Reference](https://developer.apple.com/Library/ios/documentation/UIKit/Reference/UINavigationController_Class/Reference/Reference.html)

###PopularMediaViewController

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

###Interface Builder and UITableView

Setup the `UITableView` `IBOutlet`:

![Interface Building Library](http://alfiehanssen.com/images/ios-workshop/xib-library.png)

```objc
@interface PopularMediaViewController ()
@property (nonatomic, strong) IBOutlet UITableView *tableView;
@end
```

[UITableView Class Ref](https://developer.apple.com/Library/ios/documentation/UIKit/Reference/UITableView_Class/Reference/Reference.html)  
[UITableView Delegate Protocol Ref](https://developer.apple.com/library/ios/documentation/uikit/reference/UITableViewDelegate_Protocol/Reference/Reference.html#//apple_ref/occ/intf/UITableViewDelegate)  
[UITableView Datasource Protocol Ref](https://developer.apple.com/library/ios/documentation/uikit/reference/UITableViewDataSource_Protocol/Reference/Reference.html)  

Add the relevant `UITableView` `delegate` and `datasource` protocol methods:

```objc
@interface PopularMediaViewController () <UITableViewDataSource, UITableViewDelegate>
@property (nonatomic, strong) IBOutlet UITableView *tableView;
@end

@implementation PopularMediaViewController

#pragma mark - UITableView Delegate

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{

}

#pragma mark - UITableView Datasource

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{

}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{

}

@end
```

The App will crash unless we fill in the `delegate` and `datasource` methods with some placeholder data:

```objc
#pragma mark - UITableView Delegate

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    NSString *placeholder = @"Cell title";
    UIViewController *vc = [[UIViewController alloc] init];
    [self.navigationController pushViewController:vc animated:YES];
}

#pragma mark - UITableView Datasource

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    static NSString *cellIdentifier = @"Cell";
    
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier];
    if (!cell) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:cellIdentifier];
    }
    
    cell.textLabel.text = @"Placeholder Title";
    cell.accessoryType = UITableViewCellAccessoryDisclosureIndicator;
    
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return 5;
}
```

[UITableViewCell Class Ref](https://developer.apple.com/LIBRARY/IOS/documentation/UIKit/Reference/UITableViewCell_Class/Reference/Reference.html)  

###MediaManager

Create an `NSObject` subclass named `MediaManager`.

Add to it a method named `- (void)fetchPopularMedia;` that does nothing for the time being.

Now, what do we need to do to use `MediaManager` in our `PopularMediaViewController`?

```objc
#import "MediaManager.h"

@interface PopularMediaViewController () <UITableViewDataSource, UITableViewDelegate>
@property (nonatomic, strong) IBOutlet UITableView *tableView;
@property (nonatomic, strong) MediaManager *mediaManager;
@end

@implementation PopularMediaViewController

// ...

- (void)viewDidLoad
{
    [super viewDidLoad];

    // Do any additional setup after loading the view.

    self.title = @"Media";

    self.mediaManager = [[MediaManager alloc] init];
    [self updateContent];
}

- (void)updateContent
{
    [self.mediaManager fetchPopularMedia];
}
```

The MediaManager is a "controller" class that will be responsible for fetching data from the [Instagram API](http://instagram.com/developer/endpoints/media/#get_media_popular) and converting it into "model" objects. PopularMediaViewController and ImageViewController will each contain an instance of MediaManager. They will ask those instances to return the relevant data in the appropriate format. 

```objc
#define POPULAR_MEDIA_ENDPOINT @"https://api.instagram.com/v1/media/popular?client_id="
#define INSTAGRAM_CLIENT_ID @"5609d2fb2bf74d749716bd00a9090e5e"

// The Instagram "popular media" endpoint we're hitting is documented here:
// http://instagram.com/developer/endpoints/media/#get_media_popular

@implementation MediaManager

#pragma mark - Networking

- (void)fetchPopularMedia
{
    NSString * endpoint = [NSString stringWithFormat:@"%@%@", POPULAR_MEDIA_ENDPOINT, INSTAGRAM_CLIENT_ID];
    
    NSURL *URL = [NSURL URLWithString:endpoint];
    NSURLRequest *request = [NSURLRequest requestWithURL:URL];
    
    // Use an NSURLSessionDataTask to asynchronously fetch JSON from Instagram's "popular media" endpoint
    
    __weak MediaManager * weakSelf = self;
    NSURLSession *session = [NSURLSession sharedSession];
    NSURLSessionDataTask *task = [session dataTaskWithRequest:request completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
        NSLog(@"Response: %@", response);        
    }];
    [task resume];
}

@end
```

[NSURL Class Ref](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURL_Class/Reference/Reference.html)  
[NSURLRequest Class Ref](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURLRequest_Class/Reference/Reference.html)  
[NSURLSession Class Ref](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/Introduction/Introduction.html)  
[NSURLSessionDataTask Class Ref](https://developer.apple.com/librarY/mac/documentation/Foundation/Reference/NSURLSessionDataTask_class/Reference/Reference.html)  
[NSURLResponse Class Ref](https://developer.apple.com/library/mac/documentation/cocoa/reference/foundation/classes/NSURLResponse_Class/Reference/Reference.html)  
[NSError Class Ref](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSError_Class/Reference/Reference.html)  