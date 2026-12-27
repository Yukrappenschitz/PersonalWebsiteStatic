# BookBot

![BookBot counts 75,767 words in Frankenstein and lists letter frequencies in the terminal.](/images/bookbot/bookbot-frankenstein-report.png)
[View the Frankenstein report at full size](/images/bookbot/bookbot-frankenstein-report.png)

Wrote BookBot in Python for my first Boot.dev project. Give it the path to a plain text file on the command line and it’ll count the words and rank the letters by how often they show up.

I ran it on Frankenstein.

[View BookBot on GitHub](https://github.com/Yukrappenschitz/BuildABookBot)

## A very short book

![BookBot converts Banana BANANA! to lowercase and counts two words, six a’s, four n’s and two b’s.](/images/bookbot/banana-letter-counts.svg)
[View the letter counts at full size](/images/bookbot/banana-letter-counts.svg)

`Banana BANANA!`

Two words. Six a’s, four n’s and two b’s.

The text is split on whitespace to count the words. Then the text is converted to lowercase, so shouting the second banana makes no difference.

I use a dictionary to count every character, including the space and the exclamation mark. Each character is a key and its value is the number of times I’ve come across it.

Every time the program comes across another `a`, its count is increased by one.

The characters are sorted by frequency and anything that isn’t a letter is filtered out when the report is printed to the terminal.

[All projects →](/projects/)
