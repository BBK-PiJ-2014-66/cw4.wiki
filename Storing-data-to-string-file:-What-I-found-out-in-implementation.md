# Storing data to string/file: What I found out in implementation
* It seemed sensible to split the job into two parts. First worked out how to encode the object to a String and to decode from it. Then once this was coded/tested it was simple to use this to write to/read from a file.

## XSTREAM to write XML
* Using XSTREAM is really easy. XSTREAM uses reflection and was able to make a sensible, structured human readable XML file *without any modifications of the underlying classes*. 
* Although it is described as *a simple library to serialize objects to XML and back again*


## Serialization to string
**Serialization to string** was more difficult to get to work. It was necessary to change the underlying classes to use *Serializable*.
The initial implementation using the [procedure proposed on many web sites](http://stackoverflow.com/questions/8887197/reliably-convert-any-object-to-string-and-then-back-again) could encode but failed to decode.
Got an [alternative method](http://stackoverflow.com/questions/134492/how-to-serialize-an-object-into-a-string) that uses
[base64 encoding](http://en.wikipedia.org/wiki/Base64) worked (using 
[Java 8 base64 encoding](http://blog.eyallupu.com/2013/11/base64-encoding-in-java-8.html))
but necessitated more class changes after run time exceptions. XML storage seems a much better
solution for any real word application (could parse old versions if classes where changed there is some chance of debugging user problems).


