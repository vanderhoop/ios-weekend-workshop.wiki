```objc
NSLog(@"error! %@", dictionary);
```

We don't have an `NSError` object here, but we should so let's create one. 

We'll use an objc [Category](https://developer.apple.com/library/ios/documentation/cocoa/conceptual/ProgrammingWithObjectiveC/CustomizingExistingClasses/CustomizingExistingClasses.html).

Replace the above line with:

```objc
error = [NSError errorFromResponse:dictionary];
NSLog(error.localizedDescription);
```

Note the compiler error. 

![Creating a Category](http://alfiehanssen.com/images/ios-workshop/creating-a-category.png)

NSError+Extensions.h

```objc
@interface NSError (Extensions)

+ (NSError *)errorFromResponse:(NSDictionary *)response;

@end
```

NSError+Extensions.m

```objc
#import "NSError+Extensions.h"

@implementation NSError (Extensions)

// Create a custom error based on the error JSON returned from the Instagram "popular media" endpoint
// http://instagram.com/developer/endpoints/media/#get_media_popular

+ (NSError *)errorFromResponse:(NSDictionary *)response
{
    int code = 666;
    NSString *type = @"Unknown";
    NSString *message = @"An error occurred";
    
    NSDictionary *meta = [response valueForKey:@"meta"];
    if (meta && (NSNull *)meta != [NSNull null]) {
        
        NSString *tempCode = [[response valueForKey:@"meta"] valueForKey:@"code"];
        if (tempCode && (NSNull *)tempCode != [NSNull null]) {
            code = [tempCode intValue];
        }
        
        NSString *tempType = [[response valueForKey:@"meta"] valueForKey:@"error_type"];
        if (tempType && (NSNull *)tempType != [NSNull null]) {
            type = tempType;
        }
        
        NSString *tempMessage = [[response valueForKey:@"meta"] valueForKey:@"error_message"];
        if (tempMessage && (NSNull *)tempMessage != [NSNull null]) {
            message = tempMessage;
        }
    }
    
    NSMutableDictionary *details = [NSMutableDictionary dictionary];
    [details setValue:message forKey:NSLocalizedDescriptionKey];
    
    return [NSError errorWithDomain:type code:code userInfo:details];
}

@end
```