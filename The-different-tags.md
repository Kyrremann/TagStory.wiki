In Tag Story there are three different tags. Two of the tags are physical, while the last one is using global navigation satellite system (GNSS) for localisation. When making a story the author can choose to use only one of the tags, or mix them up based on where the tag is supposed to be. There is even possible to support several types on one tag, but the if you mix GPS with QR/NFC, the GPS will most likely trigger first, as the range has to be wither then the QR/NFC distance.

Each of the tags have different hardware requirements which either broadens or narrows the usages.

## GPS
For now only Global Positioning System ([GPS](http://en.wikipedia.org/wiki/Global_Positioning_System)) works with Tag Story (and eventually support [Galileo](http://en.wikipedia.org/wiki/Galileo_(satellite_navigation)) when it is up and orbiting). GPS is the easiest tag type to implement as you only have to contribute with the coordinates and a range of how wide the detection should be, and the phone and the app does the rest of the work. One challenge with GPS is the accuracy which about 20 meters, that means that the shortest range that you can have is 10 meter (as the range is the radius of a circle around the location). It is recommended to have the range closer to 25 meter for better accuracy.

Examples of coordinates from Wikipedia [Geotagging](http://en.wikipedia.org/w/index.php?title=Geotagging&oldid=630135562#Geotagging_standards_in_electronic_file_formats)
> GPS Latitude                    : 57 deg 38' 56.83" N  
GPS Longitude                   : 10 deg 24' 26.79" E  
GPS Position                    : 57 deg 38' 56.83" N, 10 deg 24' 26.79" E

The same coordinates could also be presented as decimal degrees:

> GPS Latitude                    : 57.64911  
GPS Longitude                   : 10.40744  
GPS Position                    : 57.64911 10.40744  

The latter version is used in Tag Story. Also, GPS tags require phones with GPS.

## NFC
Near-field communication ([NFC](http://en.wikipedia.org/wiki/Near_field_communication)) is a short-range wireless communication using "sleeping" tags that are "waken" when the user holds their phones close to them (usually between 2 to 8 cm). NFC is not really that widespread, but most of the newer Android (> 4.0) have NFC, and it is also possible to buy batteries that implement this hardware feature. When making a story, it can be wise to use both NFC and QR, not forcing the need for a phone using NFC. Some users may also not be aware of that they have a phone with NFC.

Some challenges with NFC is that they require special tags if the surface is made out of metal. This is important to have in the back of your head when you are purchasing tags.

## QR-code
Quick Response Code [QR code](http://en.wikipedia.org/wiki/QR_code) is probably the most supported type of tag (with one exception) since it is only relying on the phone having a camera. Which (I think) every smart-phone has. The one thing that is required from the user is that they the [Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android) app from ZXing Team on their phone. Future versions of Tag Story will implement the Barcode Scanner part into the app for easier integration.