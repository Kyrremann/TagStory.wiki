### What is JSON and why is Tag Story using it?
[JSON](http://www.json.org/) (Javascript Object Notation) is a lightweight data-interchange format. Meaning that it is easy to read for humans and small to send between computers and phones through the internet.

Tag Story decided to go for JSON instead of for ex. XML, because it is lighter and less cluttered to read because it relies on only a title and a description (often referenced as key and value).

Example of JSON:
```json
{
    "Person":{
        "name":"Kyrre Havik Eriksen",
        "home":"Oslo, Norway"
    }
}
```

Example of XML:
```xml
<person>
    <name>Kyrre Havik Eriksen</name>
    <home>Oslo, Norway</home>
</person>
```

Take a look at our [stories](https://github.com/Kyrremann/TagStory/wiki/Stories) to see how we do it, or [make your own](https://github.com/Kyrremann/TagStory/wiki/How-to:-Create-a-story).