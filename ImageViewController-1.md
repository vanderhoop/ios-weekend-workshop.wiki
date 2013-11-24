Create the ImageViewController class, and then...

AppDelegate.m

```objc
@implementation AppDelegate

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

PopularMediaViewController.m

```objc
@implementation PopularMediaViewController

// ...

#pragma mark - UITableView Delegate

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    MediaObject *mediaObject = self.mediaObjects[indexPath.row];
    ImageViewController *vc = [[ImageViewController alloc] initWithNibName:@"ImageViewController" bundle:Nil mediaObject:mediaObject];
    [self.navigationController pushViewController:vc animated:YES];
}
```