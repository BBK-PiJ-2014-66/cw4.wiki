# What I found out in implementation
* See [[Storing data: Initial ideas|Storing data: initial ideas]] page for reasons for choice of approach.
* It seemed sensible to split the job into two parts. First worked out how to encode the object to a String and to decode from it. Then once this was coded/tested it was simple to use this to write to/read from a file.

## XSTREAM to write XML
* Using [XSTREAM](http://xstream.codehaus.org/) is really easy. Basically follow the [two minute tutorial](http://xstream.codehaus.org/tutorial.html) and the job is done.
* Although it is described as *a simple library to serialize objects to XML and back again* it does not require the underlying classes to be `Serializable`. So it is able to make a sensible, structured human readable XML file *without any modifications of the underlying classes*. 
* XSTREAM uses reflection and its use of constructors is a bit of a mystery to me. Because I have singleton objects to issue id's it was necessary to register id's after the read in to make sure that they are not reissued.
* The structure of XML document produced is interesting.

## Serialization to string
**Serialization to string** was more difficult to get to work. It was necessary to change the underlying classes to use `Serializable`.
The initial implementation using the [procedure proposed on many web sites](http://stackoverflow.com/questions/8887197/reliably-convert-any-object-to-string-and-then-back-again) could encode but failed to decode.
Got an [alternative method](http://stackoverflow.com/questions/134492/how-to-serialize-an-object-into-a-string) that uses
[base64 encoding](http://en.wikipedia.org/wiki/Base64) worked (using 
[Java 8 base64 encoding](http://blog.eyallupu.com/2013/11/base64-encoding-in-java-8.html))
but necessitated more class changes after run time exceptions. XML storage seems a much better
solution for any real word application (could parse old versions if classes where changed there is some chance of debugging user problems).


