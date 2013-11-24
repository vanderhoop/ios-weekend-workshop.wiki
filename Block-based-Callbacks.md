MediaManager.h

```objc
// Convert this:

- (void)fetchPopularMedia;

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media))completionBlock;

```

MediaManager.m

```objc
// Convert this:

- (void)fetchPopularMedia
{
    // ...
}

// Into this:

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(NSArray *media))completionBlock
{
    // ...
}

```
