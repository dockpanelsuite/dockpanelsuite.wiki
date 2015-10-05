As the sample indicates, three themes are built in
* VS 2003
* VS 2005
* VS 2012 Light

Switching among them requires closing all dock contents, and then assigning a new theme object to `DockPanel.Theme` property. More details can be found in [this function](https://github.com/dockpanelsuite/dockpanelsuite/blob/master/DockSample/MainForm.cs#L151).

To write a new theme, you can refer to the existing ones.

Lex Li has [a few blog posts](https://blog.lextudio.com/category/dockpanel-suite/) on theming when he attempted to integrate the VS 2012 Light theme to the code base, which might get you started.

The following themes are currently under development (mainly be community members),

* VS 2013 Blue (in vs2013blue branch for incubation, see [#316](https://github.com/dockpanelsuite/dockpanelsuite/issues/316) for progress)
* VS 2012 Dark (in various forks by different authors, see [#317](https://github.com/dockpanelsuite/dockpanelsuite/issues/317) for details)