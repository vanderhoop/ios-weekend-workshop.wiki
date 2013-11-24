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

// add the parseCaption method here...

// add the parseImageURL method here...
```

Check your work:

MediaManager.m

```objc
for (NSDictionary *mediaDictionary in data) {
    MediaObject *mediaObject = [[MediaObject alloc] initWithDictionary:mediaDictionary];
    [mediaObjects addObject:mediaObject];

    NSLog(@"username: %@", mediaObject.username);
    NSLog(@"caption: %@", mediaObject.caption);
    NSLog(@"imageURL: %@", mediaObject.imageURL);
}
```