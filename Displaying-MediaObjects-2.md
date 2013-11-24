MediaManager.h

````objc
@interface PopularMediaViewController () <UITableViewDataSource, UITableViewDelegate>
@property (nonatomic, strong) IBOutlet UITableView *tableView;
@property (nonatomic, strong) MediaManager *mediaManager;
@property (nonatomic, strong) NSArray *mediaObjects; // This is new!
@end

@implementation PopularMediaViewController

// ...

- (void)viewDidLoad
{
    [super viewDidLoad];
    
    // Do any additional setup after loading the view.
    
    self.title = @"Media";
    
    self.mediaObjects = [NSArray array];

    self.mediaManager = [[MediaManager alloc] init];

    [self updateContent];
}

- (void)updateContent
{
    [self.mediaManager fetchPopularMediaWithCompletionBlock:^(NSArray *media, NSError *error) {

        dispatch_sync(dispatch_get_main_queue(), ^{

            if (media) {
                self.mediaObjects = media;
                [self.tableView reloadData];
            
            } else if (error) {
                UIAlertView * alert = [[UIAlertView alloc] initWithTitle:@"An Error Occurred"
                                                                 message:error.localizedDescription
                                                                delegate:nil
                                                       cancelButtonTitle:@"Okay"
                                                       otherButtonTitles:nil];
                [alert show];
            }
        });

    }];
}
```