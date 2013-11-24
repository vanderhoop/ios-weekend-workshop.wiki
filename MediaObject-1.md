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
