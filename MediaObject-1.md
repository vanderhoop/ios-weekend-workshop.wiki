MediaObject.h

```objc
#import <Foundation/Foundation.h>

@interface MediaObject : NSObject

@property (nonatomic, strong) NSString *username;
// Add a "caption" property of type NSString here...
// Add an imageURL property of type NSURL here...

- (id)initWithDictionary:(NSDictionary *)dictionary;

@end
```

MediaObject.m

```objc
#import "MediaObject.h"

@implementation MediaObject

- (id)initWithDictionary:(NSDictionary *)dictionary
{
    self = [super init];
    if (self) {
        
        self.username = nil; // We'll fill in these values shortly...
        self.caption = nil;  // ...
        self.imageURL = nil; // ... 
    
    }
    return self;
}
```

MediaManager.m

```objc
@implementation MediaManager

#pragma mark - Networking

- (void)fetchPopularMedia
{
    // ...

    // Change this:
    if (httpResponse.statusCode == 200) {
        NSLog(@"success! %@", dictionary);
    }

    // Into this:
    if (httpResponse.statusCode == 200) {
        NSArray *media = [weakSelf mediaFromResponse:dictionary];
        NSLog(@"success! %@", media);
    }

    // ...
}
```

```objc
@implementation MediaManager

#pragma mark - Networking

- (void)fetchPopularMedia
{
    // ...
}

#pragma mark - Utilities

- (NSArray *)mediaFromResponse:(NSDictionary *)response
{
    NSMutableArray * mediaObjects = [NSMutableArray array];
    
    // If the response contains the key "data", then 
    //     store it in an NSArray
    //     loop through it and convert its contents (dictionaries)
    //     into instances of the MediaObject class
    //     and add each new instance of the MediaObject class to the mediaObjects array
    // ...

    return mediaObjects;
}
```