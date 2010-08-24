[[TOC]]

# Banners wiki page

## Description

This page will be used to have all WZ banners on one place. They can be used for signatures, for printing on materials, or for advertising. You may also edit them using provided source files, to make them more suitable for your's intended use.

## Requirements

There are no special requirements about design or any other ascpect of banners. However, try to keep the size reasonable. Recommended is 468x60 pixels. People may use them on places that have specific size limits, but it is also good to provide hi-res images in case someone needs them. It is also nice if you provide source file(PSD) so others can modify your banner to suite their needs.

You can license your banners as you wish. CC 0 license is prefered as it doesn't restrict users in any way.

## WZ Images/Materials for banners

Lots of official WZ graphics can be found here: [http://developer.wz2100.net/browser/trunk/icons/](http://developer.wz2100.net/browser/trunk/icons/)

Backdrops appearing in-game can be found here: [http://developer.wz2100.net/browser/trunk/data/base/texpages/bdrops/](http://developer.wz2100.net/browser/trunk/data/base/texpages/bdrops/)

There is some original WZ artwork, and a Warzone 2100 comic on original CD: [http://guide.wz2100.net/files/1.10/](http://guide.wz2100.net/files/1.10/)

There is a thread that was discussing changing the WZ logo. Nothing was changed, but people made some nice logos though: [http://forums.wz2100.net/viewtopic.php?f=33&t=3079](http://forums.wz2100.net/viewtopic.php?f=33&t=3079)

You can find concept art and renderings in Artwork forum: [http://forums.wz2100.net/viewforum.php?f=33](http://forums.wz2100.net/viewforum.php?f=33)

WZ homepage has some nice screenshots: [http://wz2100.net/](http://wz2100.net/),[http://wz2100.net/screenshots](http://wz2100.net/screenshots)

Wikipedia has a nice collection of WZ images: [http://commons.wikimedia.org/wiki/Warzone_2100](http://commons.wikimedia.org/wiki/Warzone_2100)

You can find even more WZ screenshots and backdrops on the internet: [http://www.google.com/images?q=warzone+2100](http://www.google.com/images?q=warzone+2100)

If nothing of that suites you, you can always make something yourself!

## User made banners

### by KukY

468x60, static, [PSD](http://forums.wz2100.net/download/file.php?id=6858):

![http://i29.tinypic.com/15czrie.jpg](http://i29.tinypic.com/15czrie.jpg)

400x40, static, [PSD](http://forums.wz2100.net/download/file.php?id=6874):

![http://i25.tinypic.com/ms0m4z.jpg](http://i25.tinypic.com/ms0m4z.jpg)

468x60, static, [PSD](http://forums.wz2100.net/download/file.php?id=6910):

![http://i28.tinypic.com/1et9jn.jpg](http://i28.tinypic.com/1et9jn.jpg)


700x160, animated: [http://i27.tinypic.com/10xt082.jpg](http://i27.tinypic.com/10xt082.jpg)

### by Claydoe

400x60, static, [Template PSD](http://forums.wz2100.net/download/file.php?id=6867):

![http://i28.tinypic.com/358p65j.jpg](http://i28.tinypic.com/358p65j.jpg)

468x60, static, [Template PSD](http://forums.wz2100.net/download/file.php?id=6867):

![http://i31.tinypic.com/wbbe2r.jpg](http://i31.tinypic.com/wbbe2r.jpg)

400x150, static, [Template PSD](http://forums.wz2100.net/download/file.php?id=6867):

![http://i27.tinypic.com/2a62l42.jpg](http://i27.tinypic.com/2a62l42.jpg)

### by Noccy

468x60, static:

![wzbanner.png](/Banners/wzbanner.png)

## Random banner script

Random banner script is a image PHP script which imitates a random banner image, resulting in a diffrent image loaded each time the script is called.

It is made and matinained by KukY.

This is the current source of the script(Commented):

```
#!php
<?php
/*
Random banner script
by KukY from http://wz2100.net/
Distributed under CC BY-NC-SA 3.0 license.
Contact the author: tonykukas@gmail.com, http://kuky.99k.org/
*/
//Define the .php file as a image.
header('Content-Type: image/jpeg');
//Add image URLs to array. Each goes in a separate line
$images[1]='Image URL 1';
$images[2]='Image URL 2';
$images[3]='Image URL 3';
_Done placing images.
_Randomize which image will we display. Value is random between 1 and nuber of strings in the array.
$displayed=rand(1,count($images,0));
//Finaly, place the image using an URL from the array.
include($images[$displayed]); 
?>
```

Currently, the script can't be found online, ready to be used.

**Usage:** Link to the script as it was a regular image. Examples:
```
<img src="random.php" alt="WZ2100 Banner: http://wz2100.net/" />
[img]random.php[/img]
```# Attachments

- [wzbanner.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Banners/wzbanner.png)
