The meeting, starting and finishing details for a walk are sent with a set of location details.
This class contains this data.

```
    public $description;        // text desription of the location
    public $time;               // time as datetime object
    public $gridref;            // OS grid reference of the location
    public $longitude;          // Longitude of the location
    public $latitude;           // Latitude of the location
    public $postcode;           // either a postcode or null
    public $postcodeLatitude;   // Longitude of the postcode or null
    public $postcodeLongitude;  // Latitude of the postcode or null
    public $exact;              // true or false

```

## Exact

The meaning of this field varies depending on the type of place

**Meeting Place** - false implies the place should not be displayed to the public

**Starting Place** - false implies that the location is the 'Rough area' of where the walk will be. In this case the start time and postcode should not be displayed. Any location on a map should indicate an area rather than a point

**Finishing Place** - false - no idea what this means