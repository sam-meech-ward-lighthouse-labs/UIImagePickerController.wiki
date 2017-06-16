# UIImagePicker
 
## Open the image picker controller
 
* Create a new iOS Project.
* In the storyboard, add a button and an imageview to the initial view controller.
* Create an outlet to the image view and an IBAction for the button that will open the image picker controller.
![Storyboard](http://i.imgur.com/wFK4TZi.png)
 
* To open the image picker controller add the following code to the button's action:
 
```objective-c
- (IBAction)pickAnImage:(UIButton *)sender {
    
    UIImagePickerController *imagePicker = [[UIImagePickerController alloc] init]; // 1
    
    imagePicker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary; // 2
    
    [self presentViewController:imagePicker animated:YES completion:nil]; // 3
}
```
 
1. Create a new UIImagePickerController. This is a subclass of UINavigationController.
2. Set the image pickers source type to be the user's photo library. We could also set this to be the user's camera if we wanted to.
3. Present the image picker controller. Because it's a Navigation controller, we can just normally present it like any other Navigation or View controller.
 
	
* We must do one last thing before we can run the app. We need to make sure that we have permission to access the user's photo library. Navigate to your project's info.plist file and add the following two keys with a description of why you need to access the user's camera or photo library: `NSPhotoLibraryUsageDescription` `NSCameraUsageDescription`
![info.plist](http://i.imgur.com/Tb9Gng0.png)
 
* Run the app, tap the button and you should be presented with the user's photo library. That's great, we can navigate around the photo library and select a user's image. But when we select an image, the view controller just dismisses and nothing else happens. How do we get access to that selected image to display in our image view? You guessed it, we'll need to use the delegate pattern.
 
## UIImagePickerControllerDelegate
* Use delegate method to get media and display it in the image view.
 
You will need to conform to the `UIImagePickerControllerDelegate` and `UINavigationControllerDelegate` and implement the following two methods:
 
```objective-c 
- (void)imagePickerControllerDidCancel:(UIImagePickerController *)picker
 
- (void)imagePickerController:(UIImagePickerController *)picker didFinishPickingMediaWithInfo:(NSDictionary<NSString *,id> *)info
```
 
To get the UIImage from the info dictionary, you can use the following code snippet: 
 
```objective-c
UIImage *selectedImage = [info objectForKey:UIImagePickerControllerOriginalImage];
```
 
## Display the camera

* Check if we can access the device's camera. If we can then display the camera, otherwise display the photo library.

```objective-c
if ([UIImagePickerController isSourceTypeAvailable:(UIImagePickerControllerSourceTypeCamera)]) {
    imagePicker.sourceType = UIImagePickerControllerSourceTypeCamera;
} else {
    imagePicker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
}
``` 
