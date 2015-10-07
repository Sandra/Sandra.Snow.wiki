Welcome to the Sandra.Snow wiki!

![][2]

Special thanks to [Tyrone Rieschiek][3] and [[Nicolas Gates](http://www.mongnr.fr)] for designing the Snow Logo! And a special thanks to [Henrik Andersson][4] for designing the Snow Byte theme. You guys are awesome <3 

And thanks to all those who have [contributed][5], love you guys also!

**Checkout these [[Blogs using Snow]]**


----------


Please use the Sidebar to get started and take a look at the SnowSite directory in the repo as a guide on how to setup your blog.

### Change Log

##### 1.8.1 ([download zip][8])

 - Fixed RSS to only render published posts (was publishing all for some reason)

----------

##### 1.8.0 ([download zip][7])
 - Added all Posts / Drafts to BaseViewModel so they are accessable anywhere ([link](https://github.com/Sandra/Sandra.Snow/issues/122))
 - Allow posts to be stored in sub directories ([link](https://github.com/Sandra/Sandra.Snow/pull/120) - thanks Stuart Grassie)
 - Added categories, authors, and all posts to RSS ([link](https://github.com/Sandra/Sandra.Snow/pull/119))
 - Fixed pathing issue on nix ([link](https://github.com/Sandra/Sandra.Snow/pull/118) - thanks blaircamp)
 - Fixed ordering of categories ([link](https://github.com/Sandra/Sandra.Snow/pull/116) - thanks Johan Nilsson)
 - Made categories case insensitive ([link](https://github.com/Sandra/Sandra.Snow/pull/115) - thanks Johan Nilsson (again :smile:))
 
***
##### 1.7.0 ([download zip][6])
 - Order posts by exact date ([link](https://github.com/Sandra/Sandra.Snow/pull/114) - thanks Erfan Noury)
 - Do not show posts in the future ([link](https://github.com/Sandra/Sandra.Snow/pull/113) - thanks Johan Nilsson)
 - New excerpt feature (Excerpt Block) (see [issue](https://github.com/Sandra/Sandra.Snow/issues/108#issuecomment-40181955) - wiki updates to come)
 - URL Formats that end in .html (see [issue](https://github.com/Sandra/Sandra.Snow/pull/105) - thanks George Hahn)
 - Updated all references

***
##### 1.6.0
 - New SnowByte theme (snowbyte) Template uses this by default
 - Old theme still available (default) uses my blog skin
 - Merging of assemblies now has 3 dll's :( but should be runable on Mono now (paths to be fixed)
 - Absolute URLs in RSS
 - Absolute URLs in Atom
 - New Atom processor
 - Allow extensions on post URLs
 - Allow copy directory to root (using . as the path)
 - New Universal analytics Extension Method (new Google Analytics crap)
 - New Page Size config option (dictates the # of items on paging)

***
##### 1.5.0
 - Minor bug fixes to stop the .exe crashing

***
##### 1.4.0
 - New `server=true` config setting, allows you to run a test server!
 - Merging of most assemblies, now requires .exe and 1 .dll

**Breaking Changes**
Now that assemblies are merged, you will need to remove all the `.dll` files except for `Nancy.ViewEngines.Razor.dll`

The `_compiler` file should now only contain `Snow.exe` and `Nancy.ViewEngines.Razor.dll` :)

***
##### 1.3.0
 - Support for `AllCategories` on the base view model (thanks [@ritasker][0])

**Breaking Changes**
Now that we have `AllCategories` defined on the base view model, category pages will now need to iterate over `AllCategories` rather than `Categories`

***
##### 1.2.0
 - Better error handling (thanks [@TheCodeJunkie][1])
 - Support for Drafts via [[Published]] attribute
 - RSS feeds updated to use absolute URLs instead of relative (fixes images not showing)
 - Some minor bug fixes

***
##### 1.0.1
 - Fixed `CustomMarkdownViewEngine` to not attempt to process Razor syntax (fixes @ in Markdown)

***
##### 1.0.0
 - Initial 1.0 Release... Enjoy!

***

[0]: https://twitter.com/ritasker
[1]: https://twitter.com/thecodejunkie
[2]: /Sandra/Sandra.Snow/wiki/images/snow.png
[3]: https://twitter.com/Inkventive
[4]: https://twitter.com/ahandersson
[5]: https://github.com/Sandra/Sandra.Snow/graphs/contributors
[6]: /Sandra/Sandra.Snow/wiki/zips/Snow-1.7.0.zip
[7]: /Sandra/Sandra.Snow/wiki/zips/Snow-1.8.0.zip
[8]: /Sandra/Sandra.Snow/wiki/zips/Snow-1.8.1.zip