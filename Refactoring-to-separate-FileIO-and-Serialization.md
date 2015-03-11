_11 March 2015_

* Have got a "finished" and functional version tagged as release 1.0.0.
* But on reflection I am not happy with the current `FileSaveRetrieve*` stuff
  * [FileSaveRetrieveImpl](https://github.com/BBK-PiJ-2014-66/cw4/blob/1.0.0/src/FileSaveRetrieveImpl.java) mixes together file input/output with the two types of serialization support. 
  * The enum [FileSaveRetrieveMethod](https://github.com/BBK-PiJ-2014-66/cw4/blob/1.0.0/src/FileSaveRetrieveMethod.java) is badly named it is an `SerializeEncodingType`

* So try refactoring _initial plan_
 * Create a separate Interface `SerialEncoder` that provides methods to encode an Object to a String and back again. This will have two implementations: `SerialEncoderXStreamXML`  and `SerialEncoderJOSBase64` (Java Object Stream Base64 encoded)