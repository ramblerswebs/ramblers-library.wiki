Contains a collection of RJsonwalkswalk objects

$walks - new RJsonwalkswalks($feed) - used internally

$walks->allWalks(); - retrieve an array of walks

$walks->sort($sortorder1, $sortorder2, $sortorder3) - sort walks into an order 
where $sortorder is one of the following
* RJsonwalkswalk::SORT_DATE 
* RJsonwalkswalk::SORT_CONTACT 
* RJsonwalkswalk::SORT_NATIONALGRADE 
* RJsonwalkswalk::SORT_LOCALGRADE 
* RJsonwalkswalk::SORT_DISTANCE 
* RJsonwalkswalk::SORT_TELEPHONE1 
* RJsonwalkswalk::SORT_TELEPHONE2
* null

Example

     `$walks->sort(RJsonwalksWalk::SORT_CONTACT, RJsonwalksWalk::SORT_TELEPHONE1, NULL);`
     `$items = $walks->allWalks();`

another
