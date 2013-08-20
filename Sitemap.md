Snow will create a sitemap.xml at the root of your blog if you have the following in your snow.config file:

    {
      "file": "sitemap.xml",
      "loop": "sitemap"
    }

It will use all links in your blog and create them at a priority of 1.00 and a frequency of "weekly".  It also uses the [SiteUrl](https://github.com/Sandra/Sandra.Snow/wiki/Site-Url) setting to create the links.