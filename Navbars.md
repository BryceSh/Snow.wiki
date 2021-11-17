# How to make a navbar
Our framework has a built-in navbar 

## How to use:<br>
`<div class="basic-navbar b-blue" id="topNavBar"></div>`<br>
You can change the colors of the navbar by changing the b-blue
Current supported colors:
* b-red
* b-orange
* b-yellow
* b-green
* b-blue
* b-purple
* b-pink

These will be moved to a Wiki paged called Colors

## Adding links to the navbar
Within the div with the class of `basic-navbar`, to add a link, do the following
`<a href="#">PAGE NAME</a>`

## Float right
To have a float right navbar, it's as simple as adding the class `navbar-right` into the div class<br>
Example:<br>
`<div class="basic-navbar b-blue navbar-right" id="topNavBar"></div>`<br>
**Note:** Default navbar will float left.

### Setting active page
To set an active page, you must add the class `class="active"` to the navbar

## Responsive
By default, this navbar is already responsive and ready for mobile viewing!

# Examples:
Please see the navbar.html file in the templates folder.