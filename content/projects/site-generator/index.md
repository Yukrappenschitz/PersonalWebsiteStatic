# Static Site Generator

![My Python parser turns the double asterisks around Python into HTML tags. The browser shows the word Python in bold.](/images/site-generator/generator-overview.svg)
[View the generator overview at full size](/images/site-generator/generator-overview.svg)

I wrote my own static site generator in Python and used it to build [this website](/projects/personal-website/). I also wrote the parser that turns all my raw Markdown files, including this one, into HTML.

Wrote unit tests for the parser and shell scripts to run the tests, build and serve the site locally and prepare it for GitHub Pages.

I’d like to improve how the parser handles code blocks and add support for nested elements.

[View the generator on GitHub](https://github.com/Yukrappenschitz/StaticSiteGenerator)
[View this website’s source on GitHub](https://github.com/Yukrappenschitz/PersonalWebsiteStatic)

## Parser and Generator

![The Projects list branches into list items. This one contains a diagram, a project link, a description and a GitHub link. CSS turns the list item into a card.](/images/site-generator/project-card-tree.svg)
[View the project card diagram at full size](/images/site-generator/project-card-tree.svg)

I wrote the whole grid of cards on my [Projects page](/projects/) as a bulleted list in Markdown.

My parser splits the page into blocks at blank lines. If every line in a block starts with a dash and a space, it’s a bulleted list. For each item, I use regular expressions to pick out the images first, then the links.

The parser stores the page as a tree of Python objects. The list has a child node for each project. Under the node for this project, you’ll find the little diagram at the top of the card, a link to the page you’re reading, a short description and a link to GitHub.

To generate the HTML, each parent node recursively gets the HTML from its children and wraps it in its own tags. At this point I still have a perfectly ordinary list. I use CSS to turn the items into cards.

## Generating the site

![My generator fills template.html with the title and HTML from content/projects/index.md to create docs/projects/index.html. It copies the stylesheet and images directly into docs/.](/images/site-generator/site-generation.svg)
[View the site generation diagram at full size](/images/site-generator/site-generation.svg)

My generator copies over the images and CSS, then works its way through my Markdown files one folder at a time. It fills in a shared HTML template with each page’s title and content and saves the result using the same folder structure.

I use the first top-level heading as the title. If I forget to include one, I’ve programmed the generator to yell at me in German until tears come out.

![The terminal shows my generator copying images and CSS, converting Markdown pages to HTML and starting a local server for a sample blog.](/images/site-generator/site-generator-local-build-log.png)
[View the sample blog’s build log at full size](/images/site-generator/site-generator-local-build-log.png)

## Testing and publishing

![In this example, the parser makes Python bold in a paragraph but keeps the double asterisks around Python in a code block.](/images/site-generator/testing-the-parser.svg)
[View the parser testing diagram at full size](/images/site-generator/testing-the-parser.svg)

If I put two asterisks on either side of a word in a paragraph, I want it to come out **bold**. If I do the same thing in a code block, I want to keep the asterisks. I use Python’s built-in `unittest` module to check the exact HTML my parser produces in both cases.

Wrote shell scripts to run the tests and another to build the site and serve it locally using Python’s built-in HTTP server.

I use a third script to build the site for GitHub Pages. Since GitHub hosts this site under the repository name, I pass that extra bit of the URL to my generator so it can adjust the links and image paths for me.

## What I still need to work on

If I leave a blank line between two Python functions in a code block, my parser decides I’ve written two paragraphs. It doesn’t support nested lists yet either. I’ll work on these and other limitations of my parser and add tests as I go.

[All projects →](/projects/)
