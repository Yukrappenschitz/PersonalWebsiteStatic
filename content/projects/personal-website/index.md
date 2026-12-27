# Personal Website and Portfolio

![I write the content in Markdown, structure the pages with HTML and style them with CSS. My Python generator builds the portfolio and GitHub Pages hosts it.](/images/personal-website/portfolio-overview.svg)
[View the portfolio overview at full size](/images/personal-website/portfolio-overview.svg)

This is my first attempt at building a personal website and portfolio. I used HTML and CSS to design a layout that works on both desktop and mobile devices.

I built the site with my own [static site generator](/projects/site-generator/) and Markdown parser, both written in Python. I write each page in Markdown, use a shared HTML template and host the finished website on GitHub Pages.

Eventually, I’d like to turn this into a dynamic website.

[View the website’s source on GitHub](https://github.com/Yukrappenschitz/PersonalWebsiteStatic)

## How I designed the website

![The header, navigation and footer are the same on every page. My generator fills in the browser tab’s title and the main content for each page.](/images/personal-website/shared-page-layout.svg)
[View the shared page layout at full size](/images/personal-website/shared-page-layout.svg)

Say I decide to rename my blog to “Things I’ll Eventually Get Around to Writing About”. How many times do I have to edit the Blog link at the top of the page?

Luckily for me, just once. The header, navigation and footer are all in the same HTML template. My generator fills in the title you see in your browser tab and everything between the header and footer.

I used CSS to give the site its dark background and mint green links. I also limited how wide the paragraphs can get so you don’t have to turn your head to finish reading a sentence on a large monitor.

Try pressing Tab a few times. You’ll see an outline around whichever link you’ve landed on. I also wrote descriptions for the diagrams and screenshots for anyone using a screen reader.

## Making the website responsive

![As the window gets narrower, the same six projects go from three columns to two and then to one. The navigation moves below the site name and wraps onto more lines.](/images/personal-website/responsive-projects.svg)
[View the three Projects page layouts at full size](/images/personal-website/responsive-projects.svg)

If you’re reading this on a PC, open my [Projects page](/projects/) and gradually make your browser window narrower.

I used CSS Grid to fit as many project cards in a row as there’s room for. Once there isn’t enough room for three, the third one gets bumped down to the next row. On smaller screens, I use a media query to stack all the cards in a single column.

I used Flexbox for the navigation at the top of the page. Once the links start getting a little too cozy with the name of the website, I move them underneath it and let them wrap onto as many lines as they need.

Even the diagram for this section moves. On a wide screen it’s off to the right. On a phone it’s right under the heading. I didn’t need any JavaScript for any of this.

## What’s next for the site?

In the meantime, I’ll keep tweaking the formatting and website navigation as I add more projects and write about them.

[All projects →](/projects/)
