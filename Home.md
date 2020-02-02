# Welcome to the Edyoda-HTML-CSS-Modules- wiki!
Topics:
* Basic Formatting Html Elements
* Block and Inline Elements
* Styles Using CSS
* Links
* Connecting Webpages
* Bookmarking using Links
* Shadows
* Borders
* Tables
* Rowspan and Colspan
* Semantic Tags - Details and Summary
* Forms
* 
* 
## Block and Inline:
[Block and Inline](https://www.edyoda.com/course/1481?episode_id=1951)
Every HTML element has a default display value which can be neither block or inline.
The block element and starts in a new line take the entire width of the screen.
These elements have a default display value of the block.
Example of a block element is div,h1,p,ol.
Div is used as a container for other Html elements if we have a heading and a paragraph we can wrap it in div.
The inline element doesn't start on a new line and only take the required line to wrap the content. 
These elements have default display value as inline
An example of an inline element is the span, img, b, i, a, <button> and many more
span is used to have multiple elements in one line.
[Html Blocks](https://www.w3schools.com/html/html_blocks.asp)

## Styles Using CSS:
[Styles using CSS](https://www.edyoda.com/course/1481?episode_id=1952)
Style group of elements with the same group of styling:
Html provides an attribute class for this purpose
class is used to call function if we want the same styling to every element without typing for every element by adding the class attribute
we need to write the class in element to call the class attribute
syntax :
        .classname {
         style used 
         }

## Links:
[Links](https://www.edyoda.com/course/1481?episode_id=1948)
Html links 
Add hyperlinks to a page
Link could be a text image or other Html element
Syntax:
       <a> href= "https://www.cricbuzz.com/"> cricbuzz</a> 

## Connecting Webpages:
[Webpages Redirecting](https://www.edyoda.com/course/1481?episode_id=1949)
HTML - Using links to connect  or navigate Webpages
lets say we have a menu when someone clicks on the home button user should redirect to homepage 

## Bookmarking Using Links:
HTML - Uniquely Identify HTML Element by using ID attribute
The ID is used to give styles to elements and used to bookmark elements
We use # for id and class we use. (dot) and class.
Bookmarking element means when user click the home section it redirects to the home section
No two HTML elements in a webpage should have the same "id".

[Font Weight Property in CSS](https://www.w3schools.com/cssref/pr_font_weight.asp)

## Shadows
[Add Shadows](https://www.w3schools.com/css/css3_shadows.asp)
How to add shadows 
CSS provides with two options one for text and for all other Html elements
The CSS text-shadow property applies shadow to text.
In its simplest use, you only specify the horizontal shadow (2px) and the vertical shadow (2px):
CSS box-shadow Property
The CSS box-shadow property applies shadow to elements.
In its simplest use, you only specify the horizontal shadow and the vertical shadow:

## Borders 
[CSS Border Properties](https://www.w3schools.com/css/css_border.asp)
The CSS border properties allow you to specify the style, width, and color of an element's border.
CSS Border Style
The border-style property specifies what kind of border to display.
The border-style property can have from one to four values (for the top border, right border, bottom border, and the left border).
CSS Border Width
The border-width property specifies the width of the four borders.

The width can be set as a specific size (in px, pt, cm, em, etc) or by using one of the three pre-defined values: thin, medium, or thick.

The border-width property can have from one to four values (for the top border, right border, bottom border, and the left border).

CSS Border Color
The border-color property is used to set the color of the four borders.

The color can be set by:

name - specify a color name, like "red"
Hex - specify a hex value, like "#ff0000"
RGB - specify a RGB value, like "RGB(255,0,0)"
transparent
The border-color property can have from one to four values (for the top border, right border, bottom border, and the left border). 

If border-color is not set, it inherits the color of the element.

## Tables
[HTML Tables](https://www.w3schools.com/html/html_tables.asp)
[To Create a Table](https://www.edyoda.com/course/1481?episode_id=2087)
To add Html table in an Html page
an Html table define with a table tag
each table row is defined with a table row tr tag
A table header is defined with the th tag. By default, table headings are bold and centered. A table data/cell is defined with the td tag.
HTML Table - Adding a Border
If you do not specify a border for the table, it will be displayed without borders.
HTML Table - Collapsed Borders
If you want the borders to collapse into one border, add the CSS border-collapse property:
A border is set using the CSS border property:
HTML Table - Adding Cell Padding
Cell padding specifies the space between the cell content and its borders.

If you do not specify a padding, the table cells will be displayed without padding.

To set the padding, use the CSS padding property:
HTML Table - Left-align Headings
By default, table headings are bold and centered.

To left-align the table headings, use the CSS text-align property:
HTML Table - Adding Border Spacing
Border spacing specifies the space between the cells.

To set the border-spacing for a table, use the CSS border-spacing property:
HTML Table - Cells that Span Many Columns
To make a cell span more than one column, use the colspan attribute:
HTML Table - Cells that Span Many Rows
To make a cell span more than one row, use the rowspan attribute:
HTML Table - Adding a Caption
To add a caption to a table, use the caption tag:

## Semantic Tags - Details and Summary[HTML - New Semantic Elements: details and summary]
[HTML details Tag](w3schools.com/tags/tag_details.asp)
The detail tag can be used to create an interactive vision that the user can open and close by clicking on it. the content of detail element is hidden by default and summary is visible
the summary tag defines a visible heading for the details element
a user can click on the summary to show high mode content
the detail tag should have a summary tag as the first child
Definition and Usage
The details tag specifies additional details that the user can view or hide on demand.

The details tag can be used to create an interactive widget that the user can open and close. Any sort of content can be put inside the details tag.

The content of a details element should not be visible unless the open attribute is set.
* Example: 
         `<details>
          <summary>Copyright 1999-2018.</summary>
          <p> - by Refsnes Data. All Rights Reserved.</p>
          <p>All content and graphics on this web site are the property of the company Refsnes Data.</p>
           </details>`

## Forms
[HTML Forms](https://www.w3schools.com/html/html_forms.asp)
Create a basic HTML Form
The HTML form element defines a form that is used to collect user input:
An HTML form contains form elements.

Form elements are different types of input elements, like text fields, checkboxes, radio buttons, submit buttons and more.
The input element is the most important form element.

The input element can be displayed in several ways, depending on the type attribute.

Here are some examples:
Type	Description
input type="text"	Defines a one-line text input field
input type="radio"	Defines a radio button (for selecting one of many choices)
input type="submit"	Defines a submit button (for submitting the form)
To  create a form we use the form element
To add an input field we use the input tag. Input element doesn't need a closing tag, the input tag requires a type attribute
Type attribute tells which type of input field it is
the input tag requires another attribute called name.
* Example:
         `<form>
          First name:<br>
          <input type="text" name="firstname"><br>
          Last name:<br>
          <input type="text" name="lastname">
          </form> `
* HTML - Adding Styles to Forms:














