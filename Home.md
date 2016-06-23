Welcome to be.shell!

This repository contains themes and features for [BE::Shell](https://sourceforge.net/projects/be-shell/).
***
###Repository structure

####Presets
As you may already know, BE::Shell presets are split into two major components:

- A configuration file named be.shell, where panels, buttons, and all the applets on your desktop are declared & configured
- A Theme folder, containing at least one file named *style.css*, where the applets from the configuration file are themed by QSS

In this repository all the config files are named after their theme, which is located under the Themes dir.
For example:

- be.shell.Code is the config for Code preset
- Themes/Code is the theme folder for Code config

This is the structure expected by the provided install script, in order to garantuee order between files and a quick installation of our presets on any GNU Linux distribution.

####Goodies
Further artworks shipped with presets - e.g. colorschemes for KDE or konsole, or a preset for a Qt Style - are located under /Themes/THEMENAME/extra, if present.  
The install script now takes care of konsole and KDE colorschemes.  
It is planned to implement such feature also for fonts and Qt styles presets.

####Scripts
All the scripts included in this repository can be found under the Scripts directory. Some are meant to be used from the config files, others are for generating dynamic menus.  
In the effort to avoid themes dependant scripts, we're trying to move all the output lines into external files, which should ensure a smooth transition between presets using the same script.   
This is still a WIP, and we hope to finish the work soon ;)

####Menus
Menus xml are located under the Menu folder. We agreed to maintain the MainMenu.xml for the GlobalMenu as simple as possible, trying to avoid static menus in favor of dynamically generated ones.  
The benefit of this approach should be that end users will get menus integrated on their system in few steps, instead of editing each one to cover specific needs or fix different paths.   
A possible drawback is that some of the scripts involved might require external dependencies.
