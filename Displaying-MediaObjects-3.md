```objc

@implementation PopularMediaViewController

// ...

- (void)updateContent
{
    [self.mediaManager fetchPopularMediaWithCompletionBlock:^(NSArray *media) {

        dispatch_sync(dispatch_get_main_queue(), ^{

            if (media) {
                self.mediaObjects = media;
                [self.tableView reloadData]; // Add this line...

            } else if (error) {
                UIAlertView * alert = [[UIAlertView alloc] initWithTitle:@"Uh Oh"
                                                                 message:@"An error occurred"
                                                                delegate:nil
                                                       cancelButtonTitle:@"Okay"
                                                       otherButtonTitles:nil];
                [alert show];
            }
        });

    }];
}

// ...

#pragma mark - UITableView Datasource

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    static NSString *cellIdentifier = @"Cell";
    
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier];
    if (!cell) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:cellIdentifier];
    }
    
    MediaObject *mediaObject = self.mediaObjects[indexPath.row];
    cell.textLabel.text = mediaObject.username;
    
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return [self.mediaObjects count];
}

@end
```