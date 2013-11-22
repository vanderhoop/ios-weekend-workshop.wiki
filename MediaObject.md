We're going to add a new method to `MediaManager` called `mediaFromResponse:` to handle this parsing:

```objc
if (httpResponse.statusCode == 200) {
    NSLog(@"success! %@", dictionary);
}
```

```objc
if (httpResponse.statusCode == 200) {
    NSArray *media = [weakSelf mediaFromResponse:dictionary];
    NSLog(@"success! %@", media);
}
```

```objc
@implementation MediaManager

#pragma mark - Networking

// ...

#pragma mark - Utilities

- (NSArray *)mediaFromResponse:(NSDictionary *)response
{
    NSMutableArray * mediaObjects = [NSMutableArray array];
    
    // Convert dictionaries into instances of the MediaObject class
    
    NSArray *data = [response valueForKey:@"data"];
    if (data && (NSNull *)data != [NSNull null]) {
        for (NSDictionary *mediaDictionary in data) {
            MediaObject *mediaObject = [[MediaObject alloc] initWithDictionary:mediaDictionary];
            [mediaObjects addObject:mediaObject];
        }
    }
    
    // Sort mediaObjects alphabetically by username
    // ...

    return mediaObjects;
}
```