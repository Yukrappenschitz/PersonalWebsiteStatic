# BookBot

![BookBot counts two words in Banana BANANA! and ranks the letters with six a’s, four n’s and two b’s.](/images/bookbot/banana-letter-counts.svg)
[View the letter counts at full size](/images/bookbot/banana-letter-counts.svg)

I wrote BookBot in Python for my first Boot.dev project. Give it the path to a plain text file on the command line and it’ll count the words and rank the letters by how often they show up.

![BookBot counts 75,767 words in Frankenstein and lists letter frequencies in the terminal.](/images/bookbot/bookbot-frankenstein-report.png)
[View the Frankenstein report at full size](/images/bookbot/bookbot-frankenstein-report.png)

[View BookBot on GitHub](https://github.com/Yukrappenschitz/BuildABookBot)

## A very short book

`Banana BANANA!`

Two words. Six a’s, four n’s and two b’s.

I split the text on whitespace to count the words. Then I convert the text to lowercase, so shouting the second banana makes no difference.

I use a dictionary to count every character, including the space and the exclamation mark. I sort the characters by frequency and filter out anything that isn’t a letter when I print the report.

[All projects →](/projects/)
