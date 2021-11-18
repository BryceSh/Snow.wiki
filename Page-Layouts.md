# Page Layouts

## Grid System
Within Snow framework, we have a built in grid system that is very easy to use. The way that our grid system works is that your screen is broken up into 12 columns. To use it, follow these steps.<br>
### To create a grid
`<div class="grid"></div>`<br>
This is to get the main grid layout. This is responsive.<br>
### Create columns
When making columns, always make sure that you have all of them equal to twelve. If not, you'll have weird page gaps.<br>
Here is how you make a column. 
`<div class="col-3"></div>`<br>
Change the number to be any number between 1-12<br>
Here are the sizings of them in case you wanted to know:
```
.col-1 {width: 8.33%;}
.col-2 {width: 16.66%;}
.col-3 {width: 25%;}
.col-4 {width: 33.33%;}
.col-5 {width: 41.66%;}
.col-6 {width: 50%;}
.col-7 {width: 58.33%;}
.col-8 {width: 66.66%;}
.col-9 {width: 75%;}
.col-10 {width: 83.33%;}
.col-11 {width: 91.66%;}
.col-12 {width: 100%;}
```
### Example
See the grid.html example within the templates folder.
<br>
## Page Wrapper
You can create a responsive page wrapper by simply using this code<br>
`<div class="page-wrapper"></div>`<br>
Anything you put inside of this div tag will scale to the website.
### Example
All of the template files have `<div class="page-wrapper"></div>` within them

