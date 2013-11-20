Xcode is the IDE ([integrated development environment](http://en.wikipedia.org/wiki/Integrated_development_environment)) that we use to build iOS Applications.   

Xcode is to software as Photoshop is to images. 

###Creating a Project

Create a new "Command Line Tool" project:

![Create a Command Line Tool](http://alfiehanssen.com/images/ios-workshop/command-line-tool.png)

The "Project Navigator":

![Navigators Pane](http://alfiehanssen.com/images/ios-workshop/navigators.png)

Open `main.c` in the editor area:

```c
int main(int argc, const char * argv[])
{
    // insert code here...
    printf("Hello, World!\n");
    return 0;
}
```

###Building

Building compiles your code, among other things: 

![Navigators Pane](http://alfiehanssen.com/images/ios-workshop/build.png)

![Navigators Pane](http://alfiehanssen.com/images/ios-workshop/build-succeeded.png)

![Navigators Pane](http://alfiehanssen.com/images/ios-workshop/build-failed.png)

###Cleaning

Cleaning clears your project's "cached" data: 
 
![Navigators Pane](http://alfiehanssen.com/images/ios-workshop/clean-succeeded.png)

###Running 

Running builds and executes your code:

```
Hello, World!
Program ended with exit code: 0
```

###Debugging

Breakpoints, the "Debug Area", and the "Debug Navigator":

![The Debug Area](http://alfiehanssen.com/images/ios-workshop/debug-area.png)

```
(lldb) p argc
(int) $0 = 1
```

![The Debug Navigator](http://alfiehanssen.com/images/ios-workshop/debug-navigator.png)
 
