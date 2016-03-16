What follows is a short 5 step tutorial showing how to use Pttn to create an app that displays _Hello World!_.

# 1. Create an Xcode project
To create a simple app project:
* Open Xcode, open the menu `File` > `New` > `Project...`, select `iOS / Application` on the left hand side, and then select `Single View Application`.
* Give the project a suitable name (e.g. _PttnHelloWorld_) and save to a suitable location on your filesystem.

# 2. Include the Pttn library
_TODO: Presumably via cocoa pods_

# 3. Modify the app delegate
In the _AppDelegate.h_ file, add the following line at the top of the file:
```Objective-C
#import "IFAppContainer.h"
```
and then create an app container instance variable by modifying the app delegate definition to the following:
```Objective-C
@interface AppDelegate : UIResponder <UIApplicationDelegate> {
    IFAppContainer *_appContainer;
}
```
In the _AppDelegate.m_ file, modify the `application:didFinishLaunchingWithOptions:` method to include a call to instantiate the app container and bind it to the app window:
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    _window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    _appContainer = [IFAppContainer bindToWindow:_window];
    [_window makeKeyAndVisible];
    return YES;
}
```

# 4. Create the app configuration
Create a file name `config.json` and copy the following JSON into it:
```JSON
{
  "rootView": {
    "*type": "WebView",
    "content": "<h1>Hello World!</h1>"
  }
}
```
This configuration will be loaded by the app container when the app starts, and tells the app container to use a web view as the app's root view. The web view will load and display the HTML specified in its _content_ property.

Make sure that the configuration file is visible in the Xcode file explorer and belongs to the app's build target.

# 5. Build and run the app
Build and run the app in the normal way. The app should compile and run, and display _Hello World!_.

