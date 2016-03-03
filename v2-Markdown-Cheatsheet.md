# Table of Contents
- [Adding missing features via HTML](#missing-features)
   - [Paragraph Alignment](#paragraph-alignment)
   - [Image alignment](#image-alignment)
   - [Heading with Static References](#head-static-ref)
- [Documenting Hidden Features](#hidden-features)
- [Reference](#reference)

```markdown
# Table of Contents
- [Adding missing features via HTML](#missing-features)
   - [Paragraph Alignment](#paragraph-alignment)
   - [Image alignment](#image-alignment)
   - [Heading with Static References](#head-static-ref)
- [Documenting Hidden Features](#hidden-features)
- [Reference](#reference)
```

# Introduction

## Workflow
1. **Incubation:** Write Documentation first as Markdown in GitHub Wiki
2. **Scrutiny:** Convert to HTML and publish in GitHub Pages
3. **Publication:** Move HTML to our web site

## Adding missing features via HTML <a name="missing-features"></a>
Markdown is already very powerful to support above's workflow. However a few important features are missing:

- [Paragraph Alignment](#paragraph-alignment)
- [Image alignment](#image-alignment)
- [Heading with Static References](#head-static-ref)

We add these features by injecting HTML code. This has to be done very carefully as this is reducing legibility of the source code and slowing down writing. Both go against the Markdown philosophy. On the other hand we are curing an ugly layout and broken links.

## Documenting Hidden Features
GitHub Flavored Markdown is already very powerful. But it took me some time to scour the internet to compile a set of Markdown phrases that work well for our documentation purpose. They are documented → [Documenting Hidden Features](#hidden-features) for reference.





# Paragraph Alignment <a name="paragraph-alignment"></a>
A paragraph in Markdown left aligned by default and offers no other alignment options.

<p align="center">A center-aligned paragraph via HTML.</p>
<p align="right">A right-aligned paragraph via HTML.</p>

```markdown
# Paragraph Alignment <a name="paragraph-alignment"></a>
A paragraph in Markdown left aligned by default and offers no other alignment options.

<p align="center">A center-aligned paragraph via HTML.</p>
<p align="right">A right-aligned paragraph via HTML.</p>
```

- **Reference:** [w3schools►HTML <p> align Attribute](http://www.w3schools.com/tags/att_p_align.asp)

# Image alignment <a name="image-alignment"></a>
## Vertical Image Alignment
An Image is vertically aligned relative to base line of the surrounding text:

Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="top"> top.

Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="middle"> middle.

Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="bottom"> bottom.

```markdown
Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="top"> top.

Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="middle"> middle.

Example for aligned to <img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png" align="bottom"> bottom.
```

- **Reference:** [w3schools►HTML <img> align Attribute](http://www.w3schools.com/tags/att_img_align.asp)


## Horizontal Aligning Images
![](https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png)

An Image is left aligned by default in markdown

<p align="center"><img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png"></p>
<p align="center">A center-aligned Image and paragraph using HTML.</p>

<p align="right"><img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png"></p>
<p align="right">A right-aligned Image and paragraph using HTML.</p>

```markdown
![](https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png)

An Image is left aligned by default in markdown

<p align="center"><img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png"></p>
<p align="center">A center-aligned Image and paragraph using HTML.</p>

<p align="right"><img src="https://cdn3.iconfinder.com/data/icons/glypho-free/64/camera-shutter-48.png"></p>
<p align="right">A right-aligned Image and paragraph using HTML.</p>
```
  

# Heading with Static References <a name="head-static-ref"></a>
## Dynamic Generated References and their problem
GitHub generates automatically an ID for every heading. You can link to it. Very few words. Very legible in Markdown source. Only problem is that when you reword your heading you will break all links referencing to it. This is very bad and happens very frequently in a document maintained over a long time with many editors.

## Static References to the rescue
By adding a developer made static reference to the heading the problem is solved.
This is done like so:

```markdown
# Heading with Static References <a name="head-static-ref"></a>
```

Now you can rename your heading yet all links referencing to it remain intact.





# Documenting Hidden Features <a name="hidden-features">
## Syntax Highlighting
- [Syntax Highlighting](https://help.github.com/articles/creating-and-highlighting-code-blocks/#syntax-highlighting)

## Links
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with tooltip](https://www.google.com "Google")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself]

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

```markdown
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with tooltip](https://www.google.com "Google")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself]

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com
```

## Images
Here's an image (hover to see the title text):

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

Reference-style: 
![alt text][logo]

Image with Link
[![alt text][logo]](https://github.com/)
Note that the link can be an heading in the document or a reference style link too!

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"

```markdown
Here's an image (hover to see the title text):

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

Reference-style: 
![alt text][logo]

Image with Link
[![alt text][logo]](https://github.com/)
Note that the link can be an heading in the document or a reference style link too!

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"
```

## YouTube Videos
They can't be added directly but you can add an image with a link to the video.

## Great Custom Side Bar
- [Example of a Great Custom Side Bar](https://github.com/gnab/remark/wiki)

```markdown
* [[Home]]
  * [[Getting started|Home#getting-started]]
  * [[How it works|Home#how-it-works]]
* [[Formatting]]
  * [[Alignment|Formatting#alignment]]
  * [[Images|Formatting#images]]
* [[Markdown]]
  * [[Slide Separators|Markdown#slide-separators]]
  * [[Slide Notes|Markdown#slide-notes]]
  * [[Slide Properties|Markdown#slide-properties]]
    * [[name|Markdown#name]]
    * [[class|Markdown#class]]
    * [[background-image|Markdown#background-image]]
    * [[count|Markdown#count]]
    * [[template|Markdown#template]]
    * [[layout|Markdown#layout]]
  * [[Content Classes|Markdown#content-classes]]
  * [[Syntax Highlighting|Markdown#syntax-highlighting]]
* [[Configuration]]
  * [[API|Configuration#api]]
* [[Using with Jekyll]]
* [[Integration with external libraries and tools]]
* [[Contributing]]
  * [[Building|Contributing#building]]
```


# Reference <a name="reference">
- [GitHub►Introduction to Markdown](https://guides.github.com/features/mastering-markdown/)
- [GitHub►Help►Writing on GitHub](https://help.github.com/categories/writing-on-github/)
- [Another Markdown Cheatsheet](https://github.com/gitlabhq/gitlabhq/blob/master/doc/markdown/markdown.md)
- [StackEdit](https://stackedit.io/editor) Great in-browser Markdown editor with automatic Table of Content creation
- [Example of a good looking layout that we can do in Markdown](http://www.pentaxforums.com/articles/pentax-news/pentax-k-1-officially-announced.html)