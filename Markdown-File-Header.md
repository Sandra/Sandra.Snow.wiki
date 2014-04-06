Headers are defined at the top of a Markdown file starting with `---` and ending with `---`. The dashes must be exactly three, no more no less.

Properties/Values are defined by left/right arguments separated by a `:`, while nested properties/values start on the following line prefixed with a space or tab.

## Example 1 ##

```
---
layout: post
category: Azure
title: Setting up Mono on nginx
series:
    name: azure-nginx
    index: 3
    part: Part 3 - Setting up Mono on nginx
---
```

## Available Properties ##

Currently this is the list of available properties:

 1. [[Title]] _(required)_
 1. [[Layout]] _(required)_
 1. [[Category / Categories|Categories]]
 1. [[Series]]
 1. [[Author|Author Support]]
 1. [[Email|Author Support]]
 1. [[Metadescription]]
 1. [[Published]]
 1. [[Dynamic-Properties]]