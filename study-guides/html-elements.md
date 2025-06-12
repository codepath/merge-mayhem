# HTML Elements and Syntax

Scrap ONE 

## Defining HTML Elements

In order to add elements to our website, we add HTML tags. There are many different types of tags that represent different types of elements (i.e text, images, buttons, containers, etc.).

![Image of different phases of lego illustrating HTML, CSS, and JS](https://user-images.githubusercontent.com/5963600/108429318-c890b480-720d-11eb-8e49-cbe2de42c596.png)


Scrap TWO
An HTML tag has 3 major components:

- **Opening Tag**: The opening tag identifies the type of HTML element. The element name between the `<>` symbols. To customize an HTML element, attributes may also be defined within the opening tags. Attributes may give the element properties that include the width, size, class or id selectors, style, etc. You can read more about various [HTML element attributes on MDN Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes).
- **Contents**: This is the information that you want displayed. Depending on the type of elements the contents can be text that is visible to the user or other nested HTML elements for container-like elements.
- **Closing Tag**: The closing tag must be identical to the opening tab with the use of a backslash `\` symbol to denote the closing tag. It contains the name of the element between the `</>` symbols.

THREE
## HTML Boilerplate

**The HTML file is the most important file when building a basic website.** Some online IDEs like [Glitch](https://glitch.com/) or [Replit](https://replit.com/), you may notice that a basic website project comes pre-loaded with at least 3 files with the names `index.html`, `style.css`, and `script.js`. These are typical generic names an HTML, CSS, and JavaScript file, but you can name your files any name you want. It is always best practice to give your files a short descriptive name so that it is easier for others to view your code.

All websites **must have at least one HTML file**, but CSS style and JavaScript script files are **optional**. To learn more about file naming conventions and organization tips, check out [MDN web docs on dealing with files](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/Dealing_with_files).

*Note:* Web servers will often default to loading the `index.html` file if multiple HTML files are present, unless otherwise specified.

FOUR
- `<input type=”number”>`: The type `number` takes in a number input. By default the `number` type allows only integers unless otherwise specified by the use of the `step` attribute.
- `<input type=”radio”>`: The type `radio` creates a clickable circular button, or a radio button. They act similarly to the `checkbox` type.


## Introducing the `div` element

The `div`, or content division element, is used to define sections or divisions of content on the webpage. When using these elements you may not see a difference from the user-view but it helps organize groups of elements within the html page.

**_But why is it necessary to organize your html elements?_**

There are many reasons why developers might use the `div` element in their code. Some of which may include:

- **Creating more readable code.** Using the `div` element makes it easier for code reviewers to see defined sections to help identify bugs, or isolate features to sections on the website.
- **For styling!** By creating defined sections, it allows developers to add custom styling to each section of their website. This is perhaps one of the most common reasons developers use `div` tags.

In order for our style sheet, or CSS file, to identify the different `div` sections, we use custom selectors. This is where attributes like `id` and `class` come in!

- `id` attribute: An id is a name that is  unique to an element. This means that no two elements can share the same `id`.
- `class` attribute: Unlike the `id` attribute, multiple elements can share the same `class` name. This can be helpful when styling similar types of sections or elements.

We will explore more about the CSS syntax used to apply styling to `id` and `class` names in the next section. For now, let’s set up the structure of our client’s personal website based on our wireframe.
