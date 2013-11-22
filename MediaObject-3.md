Use the [Instagram response](http://instagram.com/developer/endpoints/media/#get_media_popular) as a reference:

MediaObject.m

```objc
- (id)initWithDictionary:(NSDictionary *)dictionary
{
    self = [super init];
    if (self) {
        
        // Extract the data we require,
        // Checking for presence and validity of the data along the way,
        // Falling back on default values if something's amiss
        
        self.username = [self parseUsername:dictionary];
        self.caption = [self parseCaption:dictionary];
        self.imageURL = [self parseImageURL:dictionary];
    
    }
    return self;
}

- (NSString *)parseUsername:(NSDictionary *)dictionary
{
    NSString * username = @"-";

    // ...

    return username;
}

// parseCaption...

// parseImageURL...
```