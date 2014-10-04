The class holds the information about each walk, it has a number of public properties that can be accessed directly.

e.g. to display the Group Name use
```
echo $walk->$groupName;
```
A full list of these properties follows

```
    
    // administration items
    public $id;                  // database ID of walk
    public $status;              // whether the walk is published, cancelled etc
    public $groupCode;           // group code e.g. SR01
    public $groupName;           // the group name e.g. Derby & South Derbyshire
    public $updateDate;          // date of the walk as a datettime object
    public $createDate;          // date of the walk as a datettime object
    public $cancellationReason;  // text reason walk cancelled
    // basic walk details
    public $walkDate;            // date of the walk as a datettime object
    Public $dayofweek;           // day of the week as text
    public $day;                 // the day number as text
    public $month;               // the month as text
    public $title;               // title of the walk
    public $description;         // description of walk
    public $additionalNotes;     // the additional notes field as text
    public $detailsPageUrl;      // url to access the ramblers.org.uk page for this walk
    // contact
    public $isLeader;            // is the contact info for the leader of the walk
    public $contactName;         // contact name
    public $email;               // email address for contact
    public $telephone1;          // first telephone number of contact
    public $telephone2;          // second telephone number of contact
    // meeting place
    public $hasMeetPlace;        // true or false
    public $meetLocation;
    // starting place
    public $startLocation;
    // finish place
    public $isLinear;            // true if walk has a finishing place otherwise false
    public $finishLocation;
    // grades length
    public $nationalGrade;
    public $localGrade;
    public $distanceMiles;
    public $distanceKm;
    public $pace;
    Public $ascentMetres;
    Public $ascentFeet;
    // extra derived values
    public $placeTag;
    public $eventTag;

```



