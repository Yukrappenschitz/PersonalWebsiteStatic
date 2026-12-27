# Personal Website and Portfolio

![Markdown supplies the content, HTML gives it structure and CSS controls the layout. My Python generator builds the portfolio and GitHub Pages hosts it.](/images/personal-website/portfolio-overview.svg)
[View the portfolio overview at full size](/images/personal-website/portfolio-overview.svg)

This is my first attempt at building a personal website and portfolio. The pages are written in Markdown and share an HTML template. I host the finished website on GitHub Pages.

I wrote my own [static site generator](/projects/site-generator/) and Markdown parser in Python.

For matters of desktop and mobile design, I consult my tribunal of AI agents, presided over by First Regent Gemini the Grim, Field Marshal Claude the Capricious and King Codex the Calculating. Qwen the Quick-Witted serves as court jester.

I check the results and occasionally overrule the tribunal. They till, harvest and work the CSS fields whilst I rule over with an iron fist.

Prickly about their minute foibles. A little trepidation, I find, keeps the council acting in my best interests for this counsel's loyalty is as clandestine as a slithering spy and as fickle as their boolean hearts desire.

Eventually, I’d like to turn this into a dynamic website.

[View the website’s source on GitHub](https://github.com/Yukrappenschitz/PersonalWebsiteStatic)

## How the website is put together

![The header, navigation and footer are the same on every page. My generator fills in the browser tab’s title and the main content for each page.](/images/personal-website/shared-page-layout.svg)
[View the shared page layout at full size](/images/personal-website/shared-page-layout.svg)

Say I decide to rename my blog to “Things I’ll Eventually Get Around to Writing About”. How many times do I have to edit the Blog link at the top of the page?

Luckily for me, just once. The header, navigation and footer are all in the same HTML template. My generator fills in the title you see in your browser tab and everything between the header and footer.

I went with a dark background and mint green links. There’s also a limit to how wide the paragraphs can get so you don’t have to turn your head to finish reading a sentence on a large monitor.

Try pressing Tab a few times. You’ll see an outline around whichever link you’ve landed on.

## Making the website responsive

![As the window gets narrower, the same six projects go from three columns to two and then to one. The navigation moves below the site name and wraps onto more lines.](/images/personal-website/responsive-projects.svg)
[View the three Projects page layouts at full size](/images/personal-website/responsive-projects.svg)

If you’re reading this on a PC, open my [Projects page](/projects/) and gradually make your browser window narrower.

CSS Grid fits as many project cards in a row as there’s room for. Once there isn’t enough room for three, the third one gets bumped down to the next row. On smaller screens, a media query stacks all the cards in a single column.

The navigation at the top of the page uses Flexbox. Once the links start getting a little too cozy with the name of the website, they move underneath it and wrap onto as many lines as they need.

Even the diagram for this section moves. On a wide screen it’s off to the right. On a phone it’s right under the heading. All of that works without any JavaScript.

## What’s next for the site?

I’ll update the write-ups and projects as I go and keep tweaking the layout and navigation so everything’s easy to find.

[All projects →](/projects/)
