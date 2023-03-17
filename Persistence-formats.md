The persistence formats implemented include JSON, XML, and CBOR formats.

## JSON
With the JSON format the "[JettisonMappedXmlDriver](https://x-stream.github.io/javadoc/com/thoughtworks/xstream/io/json/JettisonMappedXmlDriver.html)" class was used to read and write the data to file which also uses the xStream serialization [library](https://x-stream.github.io/).

## XML
For the XML implementation the xStream [library](https://x-stream.github.io/) was solely used for the read and writing as xStream fully supports XML serialization format.

## CBOR
Concise Binary Object Representation (CBOR) implementation used the [Kotlinx Serialization CBOR](https://mvnrepository.com/artifact/org.jetbrains.kotlinx/kotlinx-serialization-cbor) gradle package for it's read and writing.
* Writing
> For the writing it converts the note ArrayList<Note> as encodeToByteArray which then gets written to file.
*  Reading
> For the reading it gets the file to read "notes.cbor" and then creates an input stream which gets passed into Cbor.decodeFromByteArray() and returns it as an ArrayList<Note>.