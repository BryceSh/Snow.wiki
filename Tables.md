# Tables
Tables are an easy way to keep data you want to display organized while looking good!

## How to use tables
First you want to create a div with the class `snow-table-responsive`<br>
Here is an example: `<div class="snow-table-responsive">{INSERT HTML}</div>`<br>
Now we want to create the table tags:<br>
`<table class="snow-table"></table>`<br>
The rest of the code is just like a normal html table. For example, each row you would use `<tr>` and for the header you would use `<th>` and each cell you would use `<td>`<br>
Example: <br>
```
<div class="snow-table-responsive>
    <table class="snow-table>
        <tr>
            <th>Name<th>
            <th>Age<th>
            <th>ID<th>
        </tr>
        <tr>
            <td>John Doe</td>
            <td>21</td>
            <td>1</td>
        </tr>
    </table>
</div>
```

## Table Styling
Within snow, we have some pre builtin coloring. Unlike buttons or divs, tables have some different color tags than normal. Here is the list of the table colors:<br>
```
t-red
t-orange
t-yellow
t-green
t-blue
t-purple
t-pink
```
To set the color, add the color tag into the class tag of the table. `<table class="snow-table t-blue">`