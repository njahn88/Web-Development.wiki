# Learnings:
Basic VS Code:
> _.className_ and press enter to create a div with a class <br/>
> _.className1.className2_ will create a div with two classes <br/>
> _h3_ enter, will create an h3. Can be used with others such as _link_, _style_, etc... <br/>
> _style="something"_ for inline style usage <br/>

# Style:
> Container
>> `.container{ display: flex; }` all immediate children will be put into a horizontal row. `.container{ display: flex; flex-direction: column; }` for top down alignment <br/>
>> making the container smaller with `width: 90vw` for 90% of the viewport width <br/>

***

> Panel
>> `background-size: cover;` this will help show more of the image that was placed in the inline style <br/>
>> `background-position: center;` centers the background image <br/>
>> `background-repeat: no-repeat;` will only show a max of one image, stretching it out <br/>
>> `height: 80vh;` expands the cards to 80% of the viewport height <br/>
>> `border-radius: 50px` sets the rounded borders for the images <br/>
>> `color: white;` sets the color of the inside text to white <br/>
>> `cursor: pointer` when hovering over the images a cursor will appear <br/>
>> `flex: 0.5;` sets all the panels to the same size, will change later with javascript <br/>
>> `margin: 10px` spaces out the panels from each other <br/>
>> `position: relative;` allows the internal h3 elements to be spaced absolute <br/>
>> `transition: flex 0.7s ease-in;` gives a transition for when switching between the panels, instead of an instant switch <br/>

***

> Panel h3
>> `font-size;` <br/>
>> `position: absolute;` <br/>
>> `bottom: 20px, left: 20px` sets the h3 text to the bottom left of the panels <br/>
>> `opacity: 0;` sets the color of the text to 0, for when the image is not selected <br/>

***

> Panel.Active (Only for the active panels)
>> `flex: 5;` if the panel is active, this will override the `flex: 0.5` from the Panel class <br/>

***

> Panel.Active h3
>> `opacity: 1;` when it is active the text will appear <br/>
>> `transition: opacity 0.3s ease-in 0.4s` will fade the opacity in from 0 -> 1 but after 0.4s have passed <br/>

***
> Media Query
>> `@media(max-midth: 480px)` only when the viewport width is below 480 pixels will these effects take place <br/>

***

> Panel:nth-of-type(4):
>> Selects the 4th of that type, ie Panel <br/>

# Javascript:
![image](https://github.com/njahn88/Web-Development/assets/101282640/cc30eb43-2207-4fac-9dce-f9991432c3e3)
> 1. Gets all the panels from the HTML with `document.querySelectAll(.panel)` querySelectAll makes sure that all panels are retrieved <br/>
> 3. Iterates through all the panels found with line 1 and adds the event listener for when the user clicks on the panel <br/>
> when this panel is clicked it will remove the active class from the panel with the function on line 10, and then add the active class <br/>
> to the clicked panel