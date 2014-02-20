Add a new UITableView property to PopularMediaViewController and make PopularMediaViewController implement the UITableViewDataSource and UITableViewDelegate protocols.

PopularMediaViewController.m

```objc
@interface PopularMediaViewController () <UITableViewDataSource, UITableViewDelegate>

@property (nonatomic, strong) IBOutlet UITableView *tableView;

@end
```

Using Interface Builder, add a UITableView to your UIViewController's view and make 3 connections between the xib file and your class file (one for the property and one for each protocol).

Next, add the relevant `delegate` and `datasource` protocol methods:

```objc
// ...

#pragma mark - UITableView Delegate

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // To be implemented
}

#pragma mark - UITableView Datasource

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    // To be implemented
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    // To be implemented
}

@end
```

[UITableView Class Ref](https://developer.apple.com/Library/ios/documentation/UIKit/Reference/UITableView_Class/Reference/Reference.html)  
[UITableView Delegate Protocol Ref](https://developer.apple.com/library/ios/documentation/uikit/reference/UITableViewDelegate_Protocol/Reference/Reference.html#//apple_ref/occ/intf/UITableViewDelegate)  
[UITableView Datasource Protocol Ref](https://developer.apple.com/library/ios/documentation/uikit/reference/UITableViewDataSource_Protocol/Reference/Reference.html)  
