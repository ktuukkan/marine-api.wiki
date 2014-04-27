Although marine-api already provides several sentence parsers, you may also write a parser yourself and integrate it in the library. Here's how:

1. First, study the source code of provided parsers to get a general idea.

2. Define an interface for your sentence by extending `net.sf.marineapi.nmea.sentence.Sentence`.

3. Implement this interface in a class that extends `net.sf.marineapi.nmea.parser.SentenceParser`.

4. Write a constructor with single `String` parameter and pass it to `SentenceParser.SentenceParser(String, String)` together with expected sentence ID.

5. Write another constructor with `net.sf.marineapi.nmea.sentence.TalkerId` parameter and pass it to `SentenceParser.SentenceParser(TalkerId, String, int)` together with sentence ID and sentence field count.

6. Implement the rest of the parser by using the protected getters and setters in `SentenceParser` to read and write sentence fields.

7. Register your parser in `net.sf.marineapi.nmea.parser.SentenceFactory` by using `registerParser(String, Class)` method. This should be done only once, preferably during the application init phase.

8. `net.sf.marineapi.nmea.io.SentenceReader` should now dispatch instances of your parser whenever it reads a matching sentence. Also, factory methods `createParser(String)` and `createParser(TalkerId, String)` can be used to parse sentences without the reader.

9. Add a test class in src/test/java in `net.sf.marineapi.nmea.parser`.
