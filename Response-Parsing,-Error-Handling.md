Convert the below pseudo-code into objc. Check out the following class references for help:

[NSJSONSerialization](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSJSONSerialization_Class/Reference/Reference.html)

```objc
NSURLSessionDataTask *task = [session dataTaskWithRequest:request completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
        
        // Convert this pseudo-code into objc:
        
        if error, print it
        else 
            convert data into an NSDictionary using the NSJSONSerialization class's method JSONObjectWithData:options:error:

            if JSON conversion generated an error, print it
            else check that response.statusCode == 200

                if 200, print the dictionary
                else print "error"   
    }];
```