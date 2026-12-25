# BookBot

I wrote BookBot in Python for my first Boot.dev project. Give it the path to a plain text file on the command line and it’ll count the words and rank the letters by how often they show up.

[View BookBot on GitHub](https://github.com/Yukrappenschitz/BuildABookBot)

![BookBot counts 75,767 words in Frankenstein and lists letter frequencies in the terminal.](/images/bookbot/bookbot-frankenstein-report.png)
[View the Frankenstein report at full size](/images/bookbot/bookbot-frankenstein-report.png)

## A very short book

`Banana BANANA!`

Two words. Six a’s, four n’s and two b’s.

I split the text on whitespace to count the words. Then I convert the text to lowercase, so shouting the second banana makes no difference.

I use a dictionary to count every character, including the space and the exclamation mark. I sort the characters by frequency and filter out anything that isn’t a letter when I print the report.

[All projects →](/projects/)
