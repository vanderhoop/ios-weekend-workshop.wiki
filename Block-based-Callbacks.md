MediaManager.h

```objc
// Convert this:

- (void)fetchPopularMedia;

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media, NSError *error))completionBlock;

```

MediaManager.m

```objc
// Convert this:

- (void)fetchPopularMedia
{
    // ...
}

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media, NSError *error))completionBlock
{
    // ...
}

```
