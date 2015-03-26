A description is needed for this option!

```
<?php

//error_reporting(E_ALL);

//ini_set('display_errors', 1);

$dir=new RDirectoryList(array(".pdf",".doc",".docx",".odt"));

$dir->listItems("images/de02documents/agm",RDirectoryList::DESC);

?>
```