ImageViewController.m

```objc
@implementation ImageViewController

- (void)viewDidLoad
{
    [super viewDidLoad];
    
    // Do any additional setup after loading the view.
    
    self.title = self.mediaObject.username;
    
    self.edgesForExtendedLayout = UIRectEdgeNone; // Ensure that our UI elements begin just after the navigationBar rather than beneath it
    
    self.captionLabel.text = self.mediaObject.caption;
    
    // We'll download and set the image here shortly...
    // ...
}
```