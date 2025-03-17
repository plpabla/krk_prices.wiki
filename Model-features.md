# Features we can use for price estimation 
Right now we don't know what features will be useful. API should make all of them available (might be optional though).


Note: categorical features are _italic_, boolean are marked with (bool)


Flat
* area
* number of rooms
* floor
* terrace / balcony (bool)
* separate kitchen (bool)
* _state_ (ready to move in, ...)
* _market_ (primary, secondary)
* _ad type_ (private, business)
* _ownership type_
* _availability_ (now, 2025, 2026 and so on)

Building
* _district_
* location lat (calculated from address)
* location lon (calculated from address)
* _heating type_
* number of floors
* build year
* garage / parking space
* elevator
* basement