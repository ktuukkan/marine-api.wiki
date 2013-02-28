# Java Marine API FAQ

## Getting started

1. install jdk
2. install one of the serial communication libraries (if needed)
2. explore the package [net.sf.marineapi.example](https://github.com/ktuukkan/marine-api/tree/master/src/main/java/net/sf/marineapi/example)
3. ...
4. profit!

## Writing a parser for your lovemost sentence type that isn't supported

1. study the source code of parsers provided in library
   * if you got the idea, stop reading and start coding
2. define interface for your sentence by extending `net.sf.marineapi.nmea.sentence.Sentence`
3. implement your interface in a class that extends `net.sf.marineapi.nmea.parser.SentenceParser`
4. write constructor with `String` parameter and pass it to `SentenceParser.SentenceParser(String, String)` with expected sentence id.
5. write another constructor with `net.sf.marineapi.nmea.sentence.TalkerId` parameter and pass it to `SentenceParser.SentenceParser(TalkerId, String, int)` with sentence id and field count
6. use the protected getters and setters in `SentenceParser` to read and write sentence data
7. register your brand new parser in `net.sf.marineapi.nmea.parser.SentenceFactory` by using `registerParser(String, Class)` method
8. `net.sf.marineapi.nmea.io.SentenceReader` will now dispatch instances of your parser whenever it reads a matching sentence
9. factory methods `createParser(String)` and `createParser(TalkerId, String)` can be used to parse sentences without reader
10. share your creation with Marine API and get fame!