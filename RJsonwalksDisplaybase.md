This is an abstract class that all walk display classes should be based on.

```
abstract class RJsonwalksDisplaybase  {
    abstract protected function DisplayWalks($walks);
}
```

Any walks display classes should look like the following. 


```
class RJsonwalksStdNextwalks extends RJsonwalksDisplaybase {

    private $nowalks = 5;

    function DisplayWalks($walks) {
     ......
    }
    function noWalks($no) {
        $this->nowalks = $no;
    }
}
```

It must define the function DisplayWalks($walks)

RJsonwalksStdNextwalks defines that name of the class and where it is stored. The class can define its own internal variables, $no

It can also define additional functions, noWalks($no).
