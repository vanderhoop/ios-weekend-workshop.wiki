The MediaManager is a "controller" class that will be responsible for fetching data from the [Instagram API](http://instagram.com/developer/endpoints/media/#get_media_popular) and converting it into "model" objects. PopularMediaViewController and ImageViewController will each contain an instance of MediaManager. They will ask those instances to return the relevant data in the appropriate format. 

MediaManager.h

```objc
#import <Foundation/Foundation.h>

@interface MediaManager : NSObject

- (void)fetchPopularMedia;

@end
```

MediaManager.m

```objc
@implementation MediaManager

#pragma mark - Networking

- (void)fetchPopularMedia
{
    NSLog(@"inside the fetchPopularMedia method!");
}
```

PopularMediaViewController.m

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
