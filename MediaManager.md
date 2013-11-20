###MediaManager

The MediaManager is a "controller" class that will be responsible for fetching data from the [Instagram API](http://instagram.com/developer/endpoints/media/#get_media_popular) and converting it into "model" objects. PopularMediaViewController and ImageViewController will each contain an instance of MediaManager. They will ask those instances to return the relevant data in the appropriate format. 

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
