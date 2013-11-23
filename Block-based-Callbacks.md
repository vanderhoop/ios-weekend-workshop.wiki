[NSURLSession Class Ref](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/Introduction/Introduction.html)

[NSURLSessionDataTask + `dataTaskWithRequest:completionHandler:`](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/Introduction/Introduction.html#//apple_ref/occ/instm/NSURLSession/dataTaskWithRequest:completionHandler:)

```objc
- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSData *data, NSURLResponse *response, NSError *error))completionHandler;
```

Use the above method declaration and docs to convert the `fetchPopularMedia` method into one that accepts a block argument that itself accepts 2 arguments, an array of MediaObjects and an NSError...

```objc
// Convert this...

- (void)fetchPopularMedia;

// Into something like this...

- (void)fetchPopularMediaWithCompletionBlock: // Fill in the block declaration here...
```

