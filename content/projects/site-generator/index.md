# Static Site Generator

![My Python parser converts double asterisks around a word into bold HTML. Unit tests check the output and shell scripts build sites locally or for GitHub Pages.](/images/site-generator/generator-overview.svg)
[View the generator overview at full size](/images/site-generator/generator-overview.svg)

I wrote my own static site generator in Python and used it to build [this website](/projects/personal-website/). I also wrote the parser that turns all my raw Markdown files, including this one, into HTML.

Wrote unit tests for the parser and shell scripts to run the tests, build and serve the site locally and prepare it for GitHub Pages.

I’d like to improve how the parser handles code blocks and add support for nested elements.

![The terminal shows my generator copying images and CSS, converting Markdown pages to HTML and starting a local server for a sample blog.](/images/site-generator/site-generator-local-build-log.png)
[View the sample blog’s build log at full size](/images/site-generator/site-generator-local-build-log.png)

[View the generator on GitHub](https://github.com/Yukrappenschitz/StaticSiteGenerator) · [View this website’s source on GitHub](https://github.com/Yukrappenschitz/PersonalWebsiteStatic)

## How I wrote the parser

I wrote the whole grid of cards on my [Projects page](/projects/) as a bulleted list in Markdown.

My parser splits the page into blocks at blank lines. If every line in a block starts with a dash and a space, it’s a bulleted list. I then use regular expressions to pick out the links in each item.

The parser stores the page as a tree of Python objects. The list has a child node for each project. The node for this project has three children of its own. There’s a link to the page you’re reading, a short description and a link to GitHub.

To generate the HTML, each parent node recursively gets the HTML from its children and wraps it in its own tags. At this point I still have a perfectly ordinary list. I use CSS to turn the items into cards.

![A list item in the parser’s tree contains a project link, a description and a GitHub link. CSS turns the resulting HTML into a project card.](/images/site-generator/project-card-tree.svg)
[View the project card diagram at full size](/images/site-generator/project-card-tree.svg)

## Generating the site

My generator copies over the images and CSS, then works its way through my Markdown files one folder at a time. It fills in a shared HTML template with each page’s title and content and saves the result using the same folder structure.

I use the first top-level heading as the title. If I forget to include one, I’ve programmed the generator to yell at me in German until tears come out.

![Python converts each Markdown page to HTML using a shared template and copies the CSS and images into the output folder.](/images/site-generator/site-generation.svg)
[View the site generation diagram at full size](/images/site-generator/site-generation.svg)

## Testing and publishing

If I put two asterisks on either side of a word in a paragraph, I want it to come out **bold**. If I do the same thing in a code block, I want to keep the asterisks. I use Python’s built-in `unittest` module to check the exact HTML my parser produces in both cases.

Wrote shell scripts to run the tests and another to build the site and serve it locally using Python’s built-in HTTP server.

I use a third script to build the site for GitHub Pages. Since GitHub hosts this site under the repository name, I pass that extra bit of the URL to my generator so it can adjust the links and image paths for me.

## What I still need to work on

If I leave a blank line between two Python functions in a code block, my parser decides I’ve written two paragraphs. It doesn’t support nested lists yet either. I’ll work on these and other limitations of my parser and add tests as I go.

[All projects →](/projects/)
