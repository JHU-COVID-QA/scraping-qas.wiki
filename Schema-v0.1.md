Here is the schema we will be using for v0.1. Please store the data as [jsonl](http://jsonlines.org/), each new line will be one json object. 

The keys and values are

- sourceUrl: Url for the source
- sourceName: name of the source (CDC, JHU, NYtimes, etc)
- dateScraped: [POSIX](https://en.wikipedia.org/wiki/Unix_time) time of what the data was scraped
- sourceDate: POSIX time of when this data was published
- lastUpdateTime (last time the story was updated): POSIX time
- needUpdate (does this need to be updated or is it static information): boolean
- containsURLs (does this contain urls): boolean
- typeOfInfo: QA, Fact, Opinion, etc?
- isAnnotated: boolean
- responseAuthority: str (if it is at JHU to know who the answer came from)
- questionUUID: UUID (stored as a string)
- answerUUID: UUID (stored as a string)
- exampleUUID: UUID (stored as a string)
- questionText: str
- answerText: str
- hasAnswer? boolean
- targetEducationLevel: "Elementary", "HS", "College", "NA"
- topic: str
- language: str of the [ISO 639-2 Code](https://www.loc.gov/standards/iso639-2/php/code_list.php)
- extraData (this contains any extra data that you think is useful): dictionary 