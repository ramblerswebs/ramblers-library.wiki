The class holds the information about each walk, it has a number of public values that can be accessed directly.

e.g. to sisplay the Group Name use
```
echo $walk->$groupName;
```
A full list of these values follows

```
    public $id;       // database ID of walk
    public $status;
    // admin
    public $groupCode;       // database ID of walk
    public $groupName;       // database ID of walk
    public $updateDate;       // date of the walk as a datettime object
    public $createDate;       // date of the walk as a datettime object
    public $cancellationReason;
    // basic walk details
    public $walkDate;       // date of the walk as a datettime object
    Public $dayofweek;
    public $day;
    public $month;
    public $title;          // title of the walk
    public $description;    // description of walk
    public $additionalNotes;
    public $detailsPageUrl; // url to access the ramblers.org.uk page for this walk
    public $isLinear;
    // contact
    public $isLeader;       // is the contact info for the leader of the walk
    public $contactName;    // contact name
    public $email;          // email address for contact
    public $telephone1;     // first telephone number of contact
    public $telephone2;     // second telephone number of contact
    // meeting place
    public $hasMeetPlace;
    public $meetTime;
    public $meetPlaceExact;
    public $meetLocation;
    // starting place
    public $startTime;
    public $startPlaceExact;
    public $startLocation;
    // finish place
    public $finishTime;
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