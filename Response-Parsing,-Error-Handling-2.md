You should have something like this:

```objc
NSURLSessionDataTask *task = [session dataTaskWithRequest:request completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
    
    if (error) {
        NSLog(@"error! %@", error.localizedDescription);
    } else {
        
        NSDictionary *dictionary = [NSJSONSerialization JSONObjectWithData:data
                                                                   options:NSJSONReadingAllowFragments
                                                                     error:&error];
        if (error){
            NSLog(@"error! %@", error.localizedDescription);
        } else {
            NSHTTPURLResponse *httpResponse = (NSHTTPURLResponse *)response;
            if (httpResponse.statusCode == 200) {
                NSLog(@"success! %@", dictionary);
            } else {
                NSLog(@"error! %@", dictionary);
            }
        }
    }
    
}];
```