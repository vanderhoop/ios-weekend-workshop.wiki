ImageViewController.m

```objc
- (void)viewDidLoad
{
    [super viewDidLoad];
    
    // Do any additional setup after loading the view.
    
    self.title = self.mediaObject.username;
    
    self.edgesForExtendedLayout = UIRectEdgeNone; // Ensure that our UI elements begin just after the navigationBar rather than beneath it
    
    self.captionLabel.text = self.mediaObject.caption;
    
    __weak ImageViewController * weakSelf = self;

    NSURLSession *session = [NSURLSession sharedSession];
    NSURLSessionDownloadTask *getImageTask = [session downloadTaskWithURL:imageURL completionHandler:^(NSURL *location, NSURLResponse *response, NSError *error) {
        if (error) {
            NSLog(@"An error occurred");
        
        } else if (location) {
            NSData *data = [NSData dataWithContentsOfURL:location];
            UIImage *downloadedImage = [UIImage imageWithData:data];
            dispatch_async(dispatch_get_main_queue(), ^{
                weakSelf.imageView.image = downloadedImage;
            });
        }
    }];
    [getImageTask resume];
}

```