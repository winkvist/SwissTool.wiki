Don't like the step-by-step approach?<br/>Skip directly to the complete plugin sample:
[SwissTool.Ext.WpfSample](https://github.com/winkvist/SwissTool.Ext.WpfSample)

# 1. Create plugin project
Create a new Class Library (.NET Framework) project in Visual Studio, targeting .NET 4.5.2 or above.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1001_create_project.jpg" width="800px">

# 2. Install SwissTool framework
Run the command `Install-Package SwissTool.Framework` in the Package Manager Console.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1002_install_framework.jpg" width="800px">

# 3. Change assembly info
Go to Properties -> Assembly information and change the details. 

This is the metadata used by SwissTool to present the plugin. 

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1003_assembly_info.jpg" width="800px">

**Note:** The GUID must be unique for each plugin. Make sure to change it if you reuse an existing template.

# 4. Create plugin class
Add a new class file to the project. You can name it anything you like, I will use ExtensionDemo.cs for this tutorial.
The class must derive from **ExtensionBase**, also make sure to override the **Initialize** method which will be your entry point of your custom code.

**Note:** You will need to add a reference to PresentationFramework and PresentationCore to use MessageBox and BitmapImage in the following example.

```csharp
namespace SwissTool.Ext.Demo
{
    using System;
    using System.Windows;
    using System.Windows.Media.Imaging;

    using SwissTool.Framework.Commanding;
    using SwissTool.Framework.Enums;
    using SwissTool.Framework.Infrastructure;

    public class ExtensionDemo : ExtensionBase
    {
        public override void Initialize()
        {
            this.Icon = new BitmapImage(new Uri("/SwissTool.Ext.Demo;component/App.png", UriKind.RelativeOrAbsolute));

            this.AddActions(new ExtensionHotKeyAction
                {
                    Identifier = "ExtensionDemoAction",
                    Name = "Do the stuff",
                    Description = "Does the stuff",
                    Command = new RelayCommand(o => this.DoTheStuff()),
                    DefaultHotKey = new ActionHotKey(HotKeyModifier.Control, HotKeyModifier.Shift, HotKey.D1),
                    Icon = new BitmapImage(new Uri("/SwissTool.Ext.Demo;component/App.png", UriKind.RelativeOrAbsolute))
                });

            this.AddMenuItems(new ExtensionMenuItem()
                {
                    Name = "A menu item that does the stuff", 
                    Description = "Does the stuff",
                    Icon = new BitmapImage(new Uri("/SwissTool.Ext.Demo;component/App.png", UriKind.RelativeOrAbsolute)), 
                    Command = new RelayCommand(o => this.DoTheStuff()) 
                });
        }

        private void DoTheStuff()
        {
            MessageBox.Show("Done with the stuff");
        }
    }
}
```

**Plugin components**<br/>
Each plugin consists of the following:<br/><br/>
**1. Icon** - An icon shown in the context menu of the main application.<br/>
**2. Actions** - A command that gets executed when a hotkey is triggered<br/>
**3. Menu items** - A menu item shown in the context menu of the main application<br/>

The action is exposed to SwissTool that will assign a global hotkey automatically using the default hotkey configuration.<br/> 
Each action have the following properties:

**Identifier** - A string identifier to uniquely identify an action within the plugin.<br/>
**Name** - The name shown in the SwissTool settings hotkey configuration screen.<br/>
**Description** - The description of the action shown as a tooltip.<br/>
**Command** - The command to execute when the action is triggered.<br/>
**DefaultHotKey** - The default hotkey combination assigned by SwissTool before it has been customized by the user.<br/>
**Icon** - The icon image shown in the user interface.

Menu items have the same definition except for Identifier and DefaultHotKey.

Add an icon image and set the Build Action to Resource:<br/><br/>
<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/2001_add_icon.jpeg" width="400px">

# 5. Package plugin
Build the solution. The file SwissTool.Ext.Demo.dll will be created.

Go to the folder where you have SwissTool installed and create a new folder for your plugin under the Extensions sub-directory.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1005_create_folder.jpeg" width="800px">

Copy the dll to that folder.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1006_insert_files.jpeg" width="800px">

# 6. Test plugin

Start (or restart if running) SwissTool.
You should now see your plugin with a menu item in the context menu of the application.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1007_test_extension.jpeg" width="500px">
<br/><br/>

You should also see the action in the application settings Extensions tab.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1008_extension_settings.jpeg" width="600px">
<br/><br/>

Press CTRL + SHIFT + 1 to verify the hotkey binding. You should see the following message.

<img src="https://github.com/winkvist/SwissTool/blob/master/docs/wiki/tutorial/1009_hotkey_test.jpeg" width="600px">
<br/><br/>

Congratulations, you have now created your first SwissTool plugin. It's that easy!