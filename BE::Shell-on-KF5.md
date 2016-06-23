## Starting the shell
To start BE::Shell on kf5 you have to use the following command instead of the one you can find into the wiki.

    kquitapp plasmashell; sleep 2; be.shell

As for starting be.shell at login instead of plasmashell, copy [be.shell.desktop](https://sourceforge.net/p/be-shell/code/ci/master/tree/be.shell.desktop) and [krunner.desktop](https://sourceforge.net/p/be-shell/code/ci/master/tree/krunner.desktop) under ~/.config/autostart.  
In the same directory, create a plasmashell.desktop file with this content:

    [Desktop Entry]
    Exec=plasmashell
    Hidden=true
    X-DBUS-StartupType=wait
    Name=Plasma Desktop Workspace
    Type=Service
    X-KDE-StartupNotify=false
    OnlyShowIn=KDE;
    X-KDE-autostart-phase=0


## Known Issues

* The systray doesn't work for Qt5 applications, while others should work as expected. This is a [known issue](http://blog.martin-graesslin.com/blog/2014/06/where-are-my-systray-icons/) since Qt officially dropped xembed support. 

* the system settings/kcm shortcuts from BE::Config (the menu that appears by right-clicking the desktop) doesn't work because it tries to execute the _systemsettings_ command instead of _systemsettings5_ (the default command in KF5) and to invoke kcmshell4 modules (kcmshell5 on KF5). This cannot be fixed because it's hard-coded in BE::Shell.  
For kcmshell4, you can obviate with menu entries or Exec commands in buttons....Or just calling kcmshell4 module_name from be.run ;)  
While as for systemsettings, you can create a symlink to workaround the issue:

        sudo ln -s /usr/bin/systemsettings5 /usr/bin/systemsettings
