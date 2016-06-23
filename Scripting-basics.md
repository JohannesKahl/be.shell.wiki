BE::Shell scripts are generally used in Label type applets, which inherit from QLabel and therefore have support for a limited HTML subset. 
Another use case is within the MainMenu.xml file for the GlobalMenu. Such scripts are used to gain informations (e.g. recently opened files) and redirect them into a xml file complete with label, commands and eventually icons. 
Last but not least, scripts can be used *in* and *for* buttons, where it is possible to perform operations such as updating the tooltip, icon, etc... Using the dbus methods from org.kde.be.shell /ButtonName.

***
## Labels

Labels are deputed to launch an executable and display its output. While in the following example no formatting is necessary:

    [ExtremelyDummyLabel]
    Exec=whoami
    PollInterval=10000
    Lines=1
    Type=Label

For more complex outputs HTML is needed.

####By Polling

With simple scripts, **polling** should suffice. If the script is not in your $PATH, use the absolute path to its location:

    [DummyLabel]
    Exec=/absolute/path/to/my/executable.sh
    PollInterval=1000
    PermittedCommands=xterm, dbus
    Lines=4
    Type=Label

Eventually, if your executable is a script, and if the script is not bash, prepend the interpreter:

    Exec=python2 /absolute/path/to/my/executable.py

PollInterval is the interval (in milliseconds) before be.shell runs the executable, while in Lines you can set how many lines of output shall be displayed by the label (notice this won't work with HTML tables).
PermittedCommands is used to enable *any* command you use within HTML hyperlink.

Examples of scripts meant to be used this way are [rss2htm](https://github.com/Bedevil/be.shell/blob/master/Scripts/rss2htm) and the [applet](https://github.com/Bedevil/be.shell/blob/master/Scripts/applet) one.

####As FiFo

A more advanced usage for Labels is the **FiFo** variant. A FiFo is essentially a pipe between two programs - in this case, our executable and BE::Shell:

    [NotSoDummyLabel]
    FiFo=/path/to/FiFo
    Lines=1
    PermittedCommands=dbus
    Type=Label

As you can see there's no *Exec* here, since the script must be executed either manually or enabled in autostart. 

Its output will be written into a file(a good practice would be writing the FiFo under /tmp or another tmpfs).
Also notice: with FiFo the key *"Lines"* has to be set to 1!

With this type of Label everytime that the FiFo file is updated, BE::Shell will immediately update the applet. 
It is wise to control the delay before the core of the script execution directly from its code.
