Here is the schema we will be using for v0.3. 
The keys and values are (additions are denoted _italics_ and deletions are not by ~~strikethroughs~~)

- sourceUrl: Url for the source
- sourceName: name of the source (CDC, JHU, NYtimes, etc)
- ~~dateScraped: [POSIX](https://en.wikipedia.org/wiki/Unix_time) time of when the data was scraped~~
- ~~sourceDate: POSIX time of when this data was published~~
- ~~lastUpdateTime (last time the story was updated): POSIX time~~
- needUpdate (does this need to be updated or is it static information): boolean
- typeOfInfo: QA, Fact, Opinion, etc?
- isAnnotated: boolean
- responseAuthority: str (if it is at JHU to know who the answer came from)
- questionUUID: UUID (stored as a string)
- answerUUID: UUID (stored as a string)
- ID: string of `<sourceName>` + `|||` + `hash(<question>)`
- questionText: str (all html removed)
- questionOriginal: str (question with original html)
- answerText: str (all html removed)
- answerOriginal: str (answer with original html)
- answerContainsURLs (does the answer contain urls): boolean
- hasAnswer? boolean
- targetEducationLevel: "Elementary", "HS", "College", ""
- targetLocation: str of location (if the data is location-specific, if not applicable, make it "")
- topic: [str, str] (list of strings)
- language: str
- extraData (this contains any extra data that you think is useful): dictionary 
- _dateLastChanged : Float, Last time that we saw the question change._


