# How to Use Markdown
Use these elements to add to and format markdown.

### HTML + CSS
Markdown allows you to use several basic HTML elements in your code. CSS has limited support and doesn't work on all platforms (like Github). Our website should fully work with CSS styles.

In General -- Markdown supports several HTML elements. CSS has limited support and doesn't work on all platforms (including Github). The ```style=""``` tag will not work on these platforms.

Our website -- Our website should support CSS using the ```style=""``` tag fully.


### Text
```Markdown
# Large heading
```
```Markdown
## Subheading
```
```Markdown
### Medium heading
```
```Markdown
#### Small heading
```
```Markdown
##### Very Small heading
```
```Markdown
###### Smallest heading
```
Paragraph text is the default style.

### Formatting
Use two asterisks or underscores before and after the text for **bold**. ```**This text is bold**``` ```__This text is also bold__```
```Markdown
**Example Text**
``` 
Use one asterisk or an underscore before and after the text for _italics_ ```*This text is italic*``` ```_This text is also italic_```
```Markdown
_Example Text_
``` 
Use two (~) before and after the text for ~~strikethrough~~.
```Markdown
~~Example Text~~
``` 
<u>Underline</u>:
```HTML
<u>Example Text</u>
``` 
Use the ```<sub>``` tag to make something <sub>subscript</sub>
```Markdown
<sub>Example Text</sub>
```
Use the ```<sup>``` tag to make something <sup>superscript</sup>
```Markdown
<sup>Example Text</sup>
```

You can insert a quote with an indent style by using ```>```
> This is a quote
```Markdown
> This is a quote
```


Highlight text (Doesn't work on Github)
```Markdown
<mark style="background: #EF893D">Highlighted Text</mark>
```

Use ```*``` or ```-``` to add bullet points
```Markdown
- List item
- List item
- List item
```
Use ```1.```, ```2.```, ```3.```, etc. to make a numbered list 
```Markdown
1. List item 1
2. List item 2
3. List item 3
```
Add a separator
```Markdown
<hr>
``` 

### Links
* Use brackets [] and parentheses () together to make a hyperlink. Link text goes in brackets and the url in the parentheses. - [Example Title](https://www.example.com) 
```Markdown
[Example Title](https://www.example.com)
```

Use ![] and another set of parentheses inside the square brackets of a link to make a button. The parentheses here specify an image url to display for the button.

    ```Markdown
    [![alt text](https://example.com/example.png)](https://www.example.com)
    ```

Example of linked image [![alt text](https://raw.githubusercontent.com/CaedmonMyers/untitled-repo/main/Images/Robohornet.png)](https://www.example.com)

### Editing Default Styles
* On our website, the styling for markdown files is stored in [css/markdown.css](https://github.com/CaedmonMyers/untitled-repo/blob/main/css/markdown.css). Changing this will edit the CSS styles for elements in markdown. To know what element to add a style for, find that element type in html and do one that corresponds to markdown.
    * So if you want to style all items with ```#```, your CSS code would be ```h1 {...```
    * Here's a few more examples of CSS styles you can use:
```CSS
/*For markdown links/buttons*/
a {...

/*For headings*/
h1 {...
h2 {...
h3 {...
h4 {...
h5 {...
h6 {...

/*For lists*/
li {...

/*For mark (you can change text color and padding)*/
mark {...
```

For more info about Markdown, use [this guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) from Github


