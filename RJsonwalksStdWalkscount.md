Displays the number of walks in the feed within an html paragraph tag, <p>

```
Number of walks: nnn
```
### Public properties

$display= new RJsonwalksStdWalkscount(); 

$display->tag="h2"; // change the html tag

$display->startText="We have "; 

$display->endText=" more walks";


The above options would output
```
<h2>We have nnn more walks</h2>
```