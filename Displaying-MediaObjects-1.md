And log the error and mediaArray arguments in your `completionBlock` in PopularMediaViewController:

```objc
- (void)updateContent
{
    [self.mediaManager fetchPopularMediaWithCompletionBlock:^(NSArray *media, NSError *error) {

        // NSLog media and error here...

    }];
}
```

