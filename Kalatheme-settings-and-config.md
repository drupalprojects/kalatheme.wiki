Your Kalatheme subtheme's settings page will be your starting place for a lot of the things you will want to use. We will summarize the key elements below:

### Select Bootstrap Library

![change bootstrap library][1]

You can change the bootstrap library of your subtheme at any time in your subtheme's settings. You can also upload a [custom library](Using-custom-Bootstrap-Libraries) or select "none" if you are using SASS (more about that [here](SASS-with-Kalatheme)).

### Toggle Display

![toggle display][3]

This works essentially how you are used to it working on other Drupal themes. The logo, site name and slogan all appear on the upper left of the header while main and secondary menus appear on the upper right. If you want to disable the display of the entire header and run a site completely with panels layouts (which would be hot by the way) you can do so by disabling logo, site name, slogan, main and secondary menus. Also, please note that if you create your own page.tpl.php in your subtheme that these options may no longer work. I would use the page.tpl.php in Kalatheme for inspiration when crafting your own page template.

### Page Titles

![pagetitles][4]

Kalatheme is built specifically for panels and panelizer. For that reason we want to give the user the maximum flexibility over their content. This includes removing the title from most of your content so that you can only add it into your content if you want. That said we realize this option is not the best for everyone so if you want to see your page titles show up normally you can just check the option here.

### Responsive Toggling and Grid Size

![responsive toggling][5]

If you find that site builders or clients are going a little too "balls to the wall" with responsive device toggling you can turn the entire feature off here. This is also where you can verify the size of your gird. In this example i am using a subtheme with a ridiculous 96 column grid. If your grid size is not showing up correctly here then you are likely a candidate for a good ole [cache clear][6]. Read more about how to actually USE responsive toggling [here](Responsive-Toggling).

### Pane and Region Styles

![classes][8]

Here you can define classes that will be available to you through the panels In Place Editor (or also the classic panels config interface if that is how you roll). I've put in some example classes to help see what it is supposed to look like. To actually learn what happens and how to use these classes you may want to consider [this](Styles-Plugin).

[1]: https://raw.githubusercontent.com/wiki/katypool/kalatheme/bootstrap_lib.PNG
[3]: https://www.drupal.org/files/toggle_0.png
[4]: https://www.drupal.org/files/pagetitles.png
[5]: https://www.drupal.org/files/responsive.png
[6]: https://drupal.org/node/42055
[8]: https://www.drupal.org/files/classes.png

  