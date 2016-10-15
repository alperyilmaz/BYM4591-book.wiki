The contents of the book is in [Markdown format](https://en.wikipedia.org/wiki/Markdown) which is a very lightweight markup language while keeping the content readable. You can idea about Markdown format in following links:

* [Markdown Summary](http://commonmark.org/help/) by CommonMark
* [Manual to Markdown](https://zapier.com/blog/beginner-ultimate-guide-markdown/) by Zapier
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Markdown Guide](https://help.ghost.org/hc/en-us/articles/224410728-Markdown-Guide) by [Ghost](https://ghost.org/)

## Adding links

If you would like to add a link to a website, you should write down the link text and URL as shown below:

```
[Markdown](https://en.wikipedia.org/wiki/Markdown) is a very lightweight markup language.
```

The text above will be rendered as: "[Markdown](https://en.wikipedia.org/wiki/Markdown) is a very lightweight markup language."

## Adding images

Actually, to insert an image, you just need to put a link to image, so the template is quite similar to `[link text](URL)` and only difference is that you need to insert an exclamation mark in the beginning. So, the template for image links is `![link text](URL)`. The URL can be link to an image from a website or it can be path and file name of a local image file. The images used in book are kept under `images/` folder. So, you need to upload the image you would like to insert to that folder and then put the following line in a file (e.g. `chapter1.md`):

```
![Şekil 1.4](images/test.png)
```

If you see a broken image icon then it means either you forgot to upload the file and it's missing or you mistyped filename.

> Please do not worry about correct figure numbering, an arbitrary number should be okay. The author will figure out correct number later.

## Adding code example

The code examples in our book are actually coming from text files located under `code/` folder. For example, the code example below is retrieved from `code/output-ornek.txt`:

![How to insert code example](code-example.png)

And the file contents are included in text via the following code:

```
<<[Şekil 1.4 Örneklerle input output anlatımı](code/output-ornek.txt)
```

So, if you would like to provide a new code example, prepare it as .txt file and upload to `code/` folder (OR you can create new file in `code/` folder in Github repo and type/paste the contents) and then put the appropriate link in text.

> In Github, you'll see a link to file contents but when book is converted into PDF format the contents of the file will be inserted.
