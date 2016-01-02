Notes on creating pages for the wiki.

You will, of course,  need a github account for this (join [here](https://github.com/join))

# Quick walkthough

There are two methods: creating and editing the page online (the easiest), and creating and editing the page offline. A compromise is to write the page offline in a text editor (e.g. notepad or similar on Windows, or TextEdit on a Mac), and then copy-paste the text into the online editor.

## Online

1. Go to https://github.com/datascibc/datasci4docs/wiki (this wiki)
2. Click the green [**New Page**](https://github.com/datascibc/datasci4docs/wiki/_new) button
3. Enter your page title
4. Write your content
5. Enter a brief note in the **Edit Message** box. If this is a new page then _'Created new page on my favourite topic'_, or if this an edit to an existing page then simply note what you did.
6. Click the green **Save Page** button, and you're done!

## On your own computer

1. Copy the wiki to your own computer (called [cloning](https://help.github.com/articles/github-glossary/) in git parlance)
    - if your comfortable at the command line then just type `git clone https://github.com/datascibc/datasci4docs.wiki.git` at the command line (after navigating to an appropriate folder)
    - otherwise just install the [Github Desktop app](https://desktop.github.com) (available for Mac and Windows); log in to your account; then go back to your browser and the wiki page and  click the [**Clone in Desktop**](github-mac://openRepo/https://github.com/datascibc/datasci4docs.wiki) button
2. Create a new file in the folder (directory) `datasci4docs.wiki` using a text editor --- both Notepad (Windows) and or TextEdit (Mac OSX) are free apps included with the operating system, or download [Atom](https://atom.io) (also free, and from GitHub).
    - name the file in a memorable way as this will also become the text that you use if you wish to [link](https://github.com/gollum/gollum/wiki#link-tag) your page elsewhere in the wiki.<sup>[1](#fn1)</sup>
    - use the `.md` (for markdown) as the file extension

    For example,

    - the course programme page would be saved in a file called `course-programme.md`
    - an 'FAQ' page would saved in a file called `faq.md`

3. Enter your content using [markdown](https://guides.github.com/features/mastering-markdown/) syntax
4. Save your file using the text editor as usual, but now switch back to the _GitHub Desktop app_, and _commit_ (aka save) and _push_ (aka sync) your changes with the version of the wiki on the website.

# Basic syntax

There are just two bits of 'plain text' writing to master in order to create your wiki page: markdown and the gollum<sup>[2](#fn2)</sup> wiki syntax. Both of just ways of writing beautiful and useful documents in a very simple, readable style, but without the need for any fancy applications. 

## Markdown

Markdown is just a systematic method for assigning _meaning_ to parts of your document. In Microsoft Word or similar, we are used to _bolding_ text using a menu or keyboard shortcut. In Markdown, just type two stars before and after the words to be emphasised (`**two stars**` becomes **two stars**). All possible options you might need are detailed at the [GitHub Markdown guide](https://guides.github.com/features/mastering-markdown/).

Just click on the **edit** button on this wiki to see this page in its original markdown format.

## Gollum wiki 

We are all familiar with wikipedia which differs from an old fashioned reference in that any term on one page can be linked to another page. To make a link, simply take the filename and enclose it in double square brackets `[[my test page]]`.

There's a teeny bit of magic here. The wiki takes any text inside the double square brackets, swaps spaces for hyphens, and then looks for a file named in the same way. `[[my test page]]` becomes `my-test-page` and will link to a file called `my-test-page.md`. Note the addition of the markdown (`.md`) extension.

You can do perform the work yourself, but then you need to use the standard markdown link syntax which puts the link text inside square brackets (i.e. `[click here]`) and then the filename follows in parentheses `(my-test-page.md)`. Together this would be typed as `[click here](my-test-page.md)` and appear to the reader as [click here](my-test-page.md).

***

<a name="fn1">1</a>: File names can only contain alpha-numeric charactacters and hyphens. No other punctuation is permitted so beware apostophes and periods etc. Filenames are not case sensitive.

<a name="fn1">2</a>: Their name not mine!
