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
