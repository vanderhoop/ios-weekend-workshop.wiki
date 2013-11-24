And log the error and mediaArray arguments in your `completionBlock` in PopularMediaViewController:

```objc
- (void)updateContent
{
    [self.mediaManager fetchPopularMediaWithCompletionBlock:^(NSArray *media) {

        dispatch_sync(dispatch_get_main_queue(), ^{

            if (media) {
                
                // NSLog media here...

            } else {

                // NSLog @"error"...

            }
        });

    }];
}
```

