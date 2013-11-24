Set up the properties and connect the Interface Builder outlets...

ImageViewController.h

```objc
#import <UIKit/UIKit.h>

@class MediaObject;

@interface ImageViewController : UIViewController
@property (nonatomic, strong) MediaObject *mediaObject;
@end
```

ImageViewController.m

```objc
@interface ImageViewController ()
@property (nonatomic, strong) IBOutlet UIImageView *imageView;
@property (nonatomic, strong) IBOutlet UILabel *captionLabel;
@end

@implementation ImageViewController

// ...
```