MediaObject.h

```objc
#import <Foundation/Foundation.h>

@interface MediaObject : NSObject

@property (nonatomic, strong) NSString *username;
// Add properties for caption and imageURL here too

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
        
        self.username = nil;
        self.caption = nil;
        self.imageURL = nil;
    
    }
    return self;
}
```

MediaManager.m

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
    // ...

    return mediaObjects;
}
```