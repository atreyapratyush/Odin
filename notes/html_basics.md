## HTML Basics
HTML consists of content enclosed within opening and closing tags, together this is called an **element**
```HTML
<p> This is a paragraph </p>
```
Here, `<p>` and `</p>` are the opening and closing tags respectively adn the content along with the tags comprise the paragraph element.

Elements such as `<img>` and `<br>` are **void elements** since they don't have closing tags.
### HTML Boilerplate
`<!DOCTYPE>` is i8sed to tell the browser the version of HTML we're using
``` HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">  
    <title>My First Webpage</title>
  </head>

  <body>
  </body>
</html>
```
- `<html>` tag encases the entire html file, `lang` is used to specify the  language of the content in the html file.
- `<head>` contains all the meta tags that are required to correctly render the website in the browser, it shoudl not have anything that has to be shown in the main webpage.
- `<meta charset = ''>` is used to define the character encoding for the file.
- `<title>` is used to set the title that will be displayed on the tab bar, if title tag is not included the title of the webpage is by default set to the file name.
- `<body>` tag contains all the elements that'll be rendered in the main webpage  
### Working with Text
- Heading Tags
  - `<h1>` to `<h6>` can be used to write titles/subtitles, h1 has the biggest size and goes on decreasing till h6.
- Paragraph Tags
  - `<p>` is used to write paragraphs, it basically adds a new line character and a one line gap between the paragrpahs.
- Text Formatting Tags
  - `<strong>` is used to bold the text enclosed within it. It is closed with the `</strong>` tag.
  - `<em>` is used to italicise the tect enclosed within it. It is closed with the `</em>` tag.
- Commenting
  - `<!-- This is a comment in html -->`
### LISTS
- Unordered Lists: Used when order of elements is not important, genrates a bulleted lists
  - `<ul>` is used to initiate ordered lists.
  - `<li>` is used to add a list element.
``` HTML
  <ul>
  List of objects
      <li>Obj 1</li>
      <li>Obj 2</li>
      <li>Obj 3</li>
  </ul>
```
- Ordered Lists: Used when order of elements is important, such as Order of Events, Recipe etc.
  - `<ol>` is used to initiate ordered lists.
  - you can have various attributes such as `<ol type = 'i'>` this is used to create a list ordered via roman numbers.
  - also another attribute in lists is `<ol start = 4>` this creates a ordered list starting from the number 4.
``` HTML
  <ol>
    Recipe
      <li>Step 1</li>
      <li>Step 2</li>
      <li>Step 3</li>
      <li>Step 4</li>
  </ol>
```
### LINKS & IMAGES
#### LINKS
- `<a> ABOUT </a>` does nothing as `<a>` tag doesn't do anything w/o attributes.
- `<a href="https://www.google.com"> GOOGLE </a>` creates a blue colour text which redirects to google.com on clicking.
- `<a href="https://www.theodinproject.com/about" target="_blank" rel="noreferrer">About The Odin Project</a>
`
  - here, `target` attribute is used to tell the browser where to open the link, by default it is set to `_self` which opens the link in the current tab, by settng it to `_blank`, it opens the link in either new tab/window.
  - the `rel` attribute directs the relation of the current page and the linked document/page.
    - `noopener`: prevents the new tab from accessing the current page, as this may lead to phising attacks, set by default in modern browsers but not in legacy browsers
    - `norefferer`: same as noopener but prevents certain details of the current page being passed.
  - The links can be either website links or links to internal pages(these can be either relative or absolute paths).
#### IMAGES
- `<img src="image address" alt="DOG">`, is used to display images on the webpage, and the src works the same as href.
  - `alt` defines the text that would be displyed in case the img can't be loaded.
  - also `height="310" width="310"` attributes can be placed inside img tag to define the size of the display image.

