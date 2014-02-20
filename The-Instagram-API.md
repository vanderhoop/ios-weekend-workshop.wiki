[Instagram API](http://instagram.com/developer/endpoints/media/#get_media_popular)

```objc
static const NSString *InstagramEndpoint = @"https://api.instagram.com/v1/media/popular?client_id=5609d2fb2bf74d749716bd00a9090e5e";

@implementation MediaManager

// ...

- (void)fetchPopularMediaWithCompletionBlock:(void (^)(BOOL success))completionBlock
{
    NSURL *URL = [NSURL URLWithString:InstagramEndpoint];
    NSURLSession *session = [NSURLSession sharedSession];
    NSURLSessionDataTask *task = [session dataTaskWithURL:URL completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {

        NSHTTPURLResponse *httpResponse = (NSHTTPURLResponse *)response;
        if (httpResponse.statusCode == 200) 
        {
            completionBlock(YES);
        } 
        else 
        {
            completionBlock(NO);
        }
        
    }];
    [task resume];
}

@end
```

[NSURLSessionDataTask Class Ref](https://developer.apple.com/librarY/mac/documentation/Foundation/Reference/NSURLSessionDataTask_class/Reference/Reference.html)  
[NSHTTPURLResponse](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSHTTPURLResponse_Class/Reference/Reference.html)  
[NSURLResponse Class Ref](https://developer.apple.com/library/mac/documentation/cocoa/reference/foundation/classes/NSURLResponse_Class/Reference/Reference.html)  