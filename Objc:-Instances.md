```objc
        // ...

        Tree *pineTree = [[Tree alloc] initWithSpecies:@"Pine" age:3];
        Tree *dogwoodTree = [[Tree alloc] initWithSpecies:@"Dogwood" age:35];
        Tree *japaneseMapleTree = [[Tree alloc] initWithSpecies:@"Japanese Maple" age:41];
    
        [pineTree printInfo];
        [dogwoodTree printInfo];
        [japaneseMapleTree printInfo];
    
        NSLog(@"\nSpecies: %@, Age: %i", dogwoodTree.species, dogwoodTree.age);

//        UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
    }
}
```

```
2013-11-17 15:19:30.111 ObjcBasics[13414:a0b] This Pine tree is 3 years old.
2013-11-17 15:19:30.112 ObjcBasics[13414:a0b] This Dogwood tree is 35 years old.
2013-11-17 15:19:30.112 ObjcBasics[13414:a0b] This Japanese Maple tree is 41 years old.
2013-11-17 15:19:32.076 ObjcBasics[13414:a0b] Species: Dogwood, Age: 35
```