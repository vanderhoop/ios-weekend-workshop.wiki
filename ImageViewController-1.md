Create the ImageViewController class, and then...

PopularMediaViewController.m

```objc
@implementation PopularMediaViewController

// ...

#pragma mark - UITableView Delegate

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    MediaObject *mediaObject = self.mediaObjects[indexPath.row];
    ImageViewController *vc = [[ImageViewController alloc] initWithNibName:@"ImageViewController" bundle:Nil mediaObject:mediaObject];
    [self.navigationController pushViewController:vc animated:YES];
}
```