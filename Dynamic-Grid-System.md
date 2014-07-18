One of the really neat things about Kalatheme 3 is its support for ANY GRID SIZE. And, by any grid size we actually mean up to 99 columns which is where Bootstrap's [customization tool][3] starts to have issues. If you want something larger than that you probably can manually add more but you also probably have other issues with which you need to deal first.

Anyway, if you are using [Panopoly Theme][4] with Kalatheme, which is VERY STRONGLY RECOMMENDED all its panels layouts will automatically be responsive and will dynamically work with any grid size of your choosing. That said, there are different levels of what "work" means based on the grid size that you choose. Here are some general guidelines, and a good number theory overview, for choosing a grid size that will work well for you.

1. I got 99 columns but but my grid aint won - really, just don't use 99 columns.
2. Don't use prime numbers for your grid size - its good to to have divisors.
3. Don't use odd numbers - Its good to be able to split something in half
4. Choose a number that has a lot of small integer divisors - such as 12, which is the default
5. Grid sizes of 6, 8, 12, 16, 24 and 48 seems to work well - bigger than that and you should personally email me and tell me why you need a grid that big because I'll be curious.

### Wow Kalatheme, this is really neat but how do I actually use a custom grid size?!?!?!

Well reader, I'm really glad you asked! Here are some fun steps to help:

1. Get a custom Bootstrap library with your grid size.
  [Create a custom Bootstrap library](Using-Custom-Bootstrap-Libraries) with the [Bootstrap customization tool][3]. The most basic example is to scroll down until you find a section called "Layout and grid system" and change the @grid-columns variable. Here is an example below of a ridiculous 96 column grid. When you are done make sure you "Compile and Download" at the bottom of the page.

  ![grid][6]

2. [Build a Kaltheme subtheme](Setup-and-Installation) with your downloaded custom Bootstrap Library
3. [Clear yo cache][8] fool!

This will reset your grid size and you can verify that change by looking at your theme settings page. For example this is what my theme settings say with my awesome 96 columns grid.

![esp][9]

If you REALLY want to be sure things are working as expected. Go to a page that uses a Panopoly layout and look for some classes like this.

![gweg][10]

[3]: http://getbootstrap.com/customize/
[4]: https://drupal.org/project/panopoly_theme
[6]: https://www.drupal.org/files/grid_1.png
[8]: https://drupal.org/node/42055
[9]: https://www.drupal.org/files/responsive.png
[10]: https://www.drupal.org/files/gridex.png
