####Qt

As for Qt based applications, you need to use a style supporting the XBar protocol, so far:

- [Bespin](http://sourceforge.net/p/cloudcity/code/HEAD/tree/) (Qt4)
- [Virtuality](https://github.com/luebking/virtuality) (Qt4/Qt5)
- [DSP](http://sourceforge.net/p/styleproject/code/ci/master/tree/) (Qt4/Qt5)
- [QtCurve](http://quickgit.kde.org/?p=qtcurve.git) (Qt4/Qt5) 

**Note for QtCurve!** XBar support is not enabled by default, but available from the settings dialog, under the tab *Menubar* check the box *XBar Support*.

####GTK2

GTK2 is supported aswell, you'll need to install [Gnome Globalmenu](https://code.google.com/p/gnome2-globalmenu/) - if you're on Arch, it can be installed directly from the [AUR](https://aur.archlinux.org/packages/gnome-globalmenu/).

After installing: 

    cd /usr/lib/gtk-2.0/modules
    ln -s libglobalmenu-plugin.so libglobalmenu-gnome.so

In order to hide the menubar from within the application, we need to create a new 'program' entry in kcmshell4 autostart (on Plasma5, kcmshell5 autostart), with the following command:

    globalmenu-settings show-local-menu FALSE 

Then, we need to create the file:

    touch `kde4-config --localprefix`/env/ggm.sh

Or, if you're on Plasma5 : 
 
    touch ~/.config/plasma-workspace/env/ggm.sh 

And copy these lines inside of it: 

    #!/bin/sh
    export GTK_MODULES=globalmenu-gnome:$GTK_MODULES

Save it and change the file permissions to be executable.

Starting from the next login, you should have GTK2 menubars exported in the GlobalMenu.