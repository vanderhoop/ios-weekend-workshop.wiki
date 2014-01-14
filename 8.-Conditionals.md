Modify `AppDelegate.m` like so:

```objc
- (void)runExamples
{
    [self variablesExample];
    
    [self conditionalExample];    
}

// ...

- (void)conditionalExample // Conditionals, sending messages
{
    NSString *name = @"Alfie";
    BOOL hasPrettyLongName = NO;
    
    if ([name length] > 10) {
        hasPrettyLongName = YES;
    } else {
        hasPrettyLongName = NO;
    }
    
    NSLog(@"Is my name pretty long? %i (%i characters)", hasPrettyLongName, [name length]);
}
```

Running should output something like this in the debug area:

```
2013-11-17 14:41:37.519 ObjcBasics[13163:a0b] Is my name pretty long? 0 (5 characters)
```
