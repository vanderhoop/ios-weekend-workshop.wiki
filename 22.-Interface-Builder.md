Add a new [UITableView](https://developer.apple.com/Library/ios/documentation/UIKit/Reference/UITableView_Class/Reference/Reference.html) property to PopularMediaViewController and make PopularMediaViewController implement the UITableViewDataSource and UITableViewDelegate protocols.

PopularMediaViewController.m

```objc
@interface PopularMediaViewController () <UITableViewDataSource, UITableViewDelegate>

@property (nonatomic, strong) IBOutlet UITableView *tableView;

@end

@implementation PopularMediaViewController

// ...
```

Using Interface Builder, add a UITableView to your UIViewController's view and make 3 connections between the xib file and your class file (one for the property and one for each protocol).