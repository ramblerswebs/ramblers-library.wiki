Displays the number of walks in the feed within an html paragraph tag, <p>

```
Number of walks: nnn
```
### Public properties

`$display= new RJsonwalksStdWalkscount();`  // define the display method

`$display->tag="h2";` // change the html tag to a header tag

`$display->startText="We have ";` // set the text before the number

`$display->endText=" more walks";`  // set the text after the number


The above options would output
```
<h2>We have nnn more walks</h2>
```