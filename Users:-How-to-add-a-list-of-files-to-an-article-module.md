This option allows you add a list of all documents of a particular type within a folder.
So in the example below files of the four types listed will be displayed. 
They are listed from the specified folder , firstly in descending order and in the second example in alphabetical order.

* filename1.pdf
* filename2.pdf

```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$dir=new RDirectoryList(array(".pdf",".doc",".docx",".odt"));
$dir->listItems("images/de02documents/agm",RDirectoryList::DESC);
?>

<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$dir=new RDirectoryList(array(".pdf",".doc",".docx",".odt"));
$dir->listItems("images/de02documents/agm");
?>
```