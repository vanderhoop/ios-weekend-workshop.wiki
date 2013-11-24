MediaManager.h

```objc
// Convert this:

- (void)fetchPopularMedia;

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media, NSString *errorString))completionBlock;

```

MediaManager.m

```objc
// Convert this:

- (void)fetchPopularMedia
{
    // ...
}

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media, NSString *errorString))completionBlock
{
    // ...
}

```
