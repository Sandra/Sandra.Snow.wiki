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
		|-- post.cshtml **[required]**
	|-- /images
	|-- /javascripts
	|--/ stylesheets
	|-- about.cshtml
	|-- archive.cshtml
	|-- categories.cshtml
	|-- category.cshtml
	|-- drafts.cshtml
	|-- index.cshtml **[required]**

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
Create your own theme by either copying the default theme, or adding a new folder to the `themes` directory with the new name of your theme, i.e. my-awesome-sandra-theme (names should contain letters, number and hyphens only). Then add a new folder `_layouts`, and two empty files, `/_layouts/post.cshtml` and `index.cshtml`.

Congratulations, you have just created your first Sandra Snow theme. It won't do anything, but it's a valid theme none the less.

##### The post list
`index.cshtml` gets passed an object called `ContentViewModel` which can be used with a `@foreach` helper to output each post. E.g.

		@foreach(var postPaged in Model.PostsPaged) {
			// here we are within the context of a single post
			// whatever you put here gets run for each post in Model.PostsPaged
		}

###### Pagination

		@if (Model.HasPreviousPage) {
			if (Model.PreviousPage == 1) {
				// this would be a link to the homepage
			}
			else {
				// this would be a link to the previous page
			}
		}
		@if (Model.HasNextPage) {
			// this would be a link to the next page
		}

##### Outputting individual posts
Once you're in the context of a single post, either when looping through the posts list on the homepage or inside `post.cshtml` you access to the properties of a post.

Currently these are:

- Title - _post title_
- Url - _the relative URL for a post_
- Content - _post HTML_
- Date - _date post was published_
- Author - _post author_
- ContentExcerpt - _an excerpt of the full post that should be displayed on the homepage_
- Series - _a post that is part of a series of posts_ (see below for more details)
- Categories - _the tags of the post_
- Published - _the published state of a post_ (see below for more details)

Each of these properties can be output by using the standard Razoe expression, e.g. `@Model.Title`.

###### Series
When inside the context of a single post, the following series data is available:

- `Series.Name` - the name of the series
- `Series.Current` - the current part of the series being displayed
- `Series.Parts` - the other posts that are `Part` of the series
- Each `Part` has the following data available:
	- `Name` - the name of the post
	- `Url` - the relative URL for the part

###### Published
The `Published` property of a post determines where, and if, a post is to be displayed on the homepage.

Currently there are 3 states of published, and these are:
- True - _the post will be displayed on the homepage_
- Private - _the post will not be displayed on the homepage_
- Draft - _the post will not be displayed on the homepage, but if the optional `drafts.cshtml` page template is being used, the post will show up on this page_

### Troubleshooting Themes

