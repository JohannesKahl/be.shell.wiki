
###Repository structure

***
As you may already know, BE::Shell presets are split into two major components:

- A configuration file where panels, buttons, and all the applets on your desktop are declared & configured
- A Theme folder, containing at least one file named *style.css*, where the applets from the configuration file are themed by QSS

In this repository all the config files are named after their theme, which is located under the Themes dir.
For example:

- **Config/Vertex.conf** is the config for the Vertex preset
- **Themes/Vertex** is the theme folder for the Vertex config
 - **Themes/Vertex/style.css** the main stylesheet 
 - **Themes/Vertex/style.css.d/*.css** furhter stylesheets 
 - **Themes/Vertex/extra** contains goodies such as colors scheme files for apps
 - **Themes/Vertex/PANEL_NAME** a directory with png icons, used to override system icons for all the applets within the panel
 - **Themes/Vertex/PANLE_NAME/APPLET_ID** same as above, used to provide icons for the specific applet within the panel

This is the structure expected by the provided [be.installer](https://github.com/Hombremaledicto/be.shell/blob/master/be.installer) script, in order to garantuee order between files and a quick installation of our presets on any GNU Linux distribution.
***

####Goodies
Further artworks shipped with presets - e.g. colorschemes for KDE or konsole, or a preset for a Qt Style - are located under /Themes/THEMENAME/extra, if present.  
The be.installer script now takes care of konsole and KDE colorschemes(KDE4 only).  
***

####Scripts
All the scripts included in this repository can be found under the Scripts directory. Some are meant to be used from the config files, others are for generating dynamic menus.  
In the effort to avoid themes dependant scripts, we're trying to move all the output lines into external files, which should ensure a smooth transition between presets using the same script.   
***

####Menus
Menus xml are located under the Menu folder. We agreed to maintain the MainMenu.xml for the GlobalMenu as simple as possible, trying to avoid static menus in favor of dynamically generated ones.  
The benefit of this approach should be that end users will get menus integrated on their system in few steps, instead of editing each one to cover specific needs or fix different paths.   
A possible drawback is that some of the scripts involved will require external dependencies.
