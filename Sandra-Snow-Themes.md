### Switching Themes
Sandra Snow themes live in the `themes/` directory.

If you want to use a different theme from the default theme, change the `"theme"` configuration value in `snow.config` to `"SnowByte"` to change theme to the theme used by [[Sandra.Snow.Template|https://github.com/Sandra/Sandra.Snow.SnowTemplate]].

If you want to make your own theme, we recommend copying and renaming the default theme directory and editing the templates to give your Sandra Snow blog your own unique look.

### What is the Nancy Razor View Engine
Sandra Snow uses the Nancy Razor View Engine to give you the opportunity to write your custom theme templates using the Razor syntax that is used by ASP.NET MVC (_**NOTE:** the implementation may differ from the implementation used by ASP.NET MVC_).

More information can be found [[here|https://github.com/NancyFx/Nancy/wiki/Razor-View-Engine]]

### About Sandra Snow Themes


### File Structure of Sandra Snow Themes
The recommended file structure is:
	
	.
	|-- /_layouts
		|-- default.cshtml
		|-- post.cshtml
	|-- /images
	|-- /javascripts
	|--/ stylesheets
	|-- about.cshtml
	|-- archive.cshtml
	|-- categories.cshtml
	|-- category.cshtml
	|-- drafts.cshtml
	|-- index.cshtml

`/_layouts/post.cshtml` and `index.cshtml` are currently the only files that are required. 

##### /_layouts/default.cshtml
This is the base template which contains all the standard bits of HTML that have to appear on every page - the `<html>`, `<head>` and `<body>` tags, as well as any other HTML that makes up repeated sections for the blog.

The default template contains the Razor expression `@RenderBody` to denote where the content from templates which use the default template goes.

Page templates then have: 

	@{
		Layout = "default.cshtml"
	}

at the top of the template to specify that they should use the default template, and that their content should be placed into the place in `default.cshtml` where `@RenderBody` is defined.

##### index.cshtml
This is the homepage template, and uses `default.cshtml`. The homepage gets a paged list of posts that should be displayed, and `index.cshtml` defines how each post should be displayed.

The template uses a `@foreach` helper to output the list of posts. This is followed by _previous_ and _next_ buttons to allow you to go to the previous and next pages (if more than 1 page of posts exists. Currently Sandra Snow displays 10 posts per page) using `@Model.HasPreviousPage` and `@Model.HasNextPage` helpers to determine which button to show.

##### /_layouts/post.cshtml
This is the template for a single post, which also uses `default.cshtml`.

The post template uses the `@Model` accessor to output the details of the post.

### Creating Your Own Theme


### Troubleshooting Themes

