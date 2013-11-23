```objc
// Convert this...

- (void)fetchPopularMedia;

// Into something like this...

- (void)fetchPopularMediaWithCompletionBlock: // Fill in the block declaration here...

// Your block argument should itself accept 2 arguments, an NSArray of MediaObjects and an NSError
// Remember to modify the method signature in the header and implementation files
// And remember to change how it's invoked in PopularMediaViewController too
```

Use the docs and the `dataTaskWithRequest:completionHandler:` declaration for reference:

[NSURLSession Class Ref](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/Introduction/Introduction.html)

[NSURLSessionDataTask + `dataTaskWithRequest:completionHandler:`](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSession_class/Introduction/Introduction.html#//apple_ref/occ/instm/NSURLSession/dataTaskWithRequest:completionHandler:)

```objc
- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSData *data, NSURLResponse *response, NSError *error))completionHandler;
```