# Choosing a Popup
There are two types of popups available for usage, a simple popup with predetermined HTML (Use your browsers Find shortcut for simplePopup in index.html) and an advanced popup, where you declare the HTML to be used.

## Simple Popups
Creating a simple popup is a self explanatory task using the parameters of the `helper.popup.createSimple` method. If you can't understand them, use the table below for an explanation.
| Parameter | Usage | Type |
| ----------- | ----------- | ----------- |
| x | Declares the width of the popup. | number |
| y | Declares the height of the popup. | number |
| text | Declares the text content of the popup. | string |
| noButton | Declares if your popup should have an OK button. | boolean |
| doWhat | Use "default" if your popup is informational, for additional function, see `helper.popup.simpleClicked`. | string |
| title | Declares the title of your popup. Use "" for a blank title | string |
| backButton | Should your popup have a clickable Back button? | boolean |
| isError | Is your popup an error (red border)? | boolean |

## Advanced Popups
> Warning: Advanced Popups are still in beta and are subject to change

Advanced popups have only three parameters, `x`, `y`, and `html`. `x` and `y` serve the same purpose as in a simple popup, width and height, but `html` is different. `html` declares the HTML for the popup, and has a few differences and quirks that might need to be known. First, the default color for text is white, so you need to use the `popup-content` class for all of your text. Second, buttons by default aren't placed inside the popup, so you will need to manually create one. Third, popup button function is not currently implemented as a feature within the createAdvanced popup method, so for a special button popup you will need to create a new function and place it in your button's `onclick` attribute. <br>
Example of a valid advanced popup: <br>
```
helper.popup.createAdvanced(300,200,"<p class='popup-content'>hello everyone!</p> \
    <p class='popup-content'>this is another line of text!</p> \
    <button onclick='helper.popup.destroyAdvanced()' id='simplePopupButton' class='popup-button'>This destroys the popup!</button> \
");
```
Like in the example above, for code readability, you should break up each element with a **backslash** inside your `html` string.

