~~For now see the [default story](https://github.com/Kyrremann/TagStory/blob/master/assets/defaultStory.json) in its JSON-format.~~
Later, when the [Story Creator](https://github.com/Kyrremann/TagStory-StoryCreator) page is done, we will add a How-To video there.

Underneath you can see an example of how a story with two tags looks like, and all the values you need to fill out. Some are marked with optional, meaning that they can be ignored.
````json
{
  "story": {
    "UUID": "string id",
    "author": "the name of the authors",
    "editors": [ "will consist of a list of user id's that can edit the story, not yet implemented" ],
    "title": "the title of the story",
    "release_date": "the day for release",
    "agegroup": "can be a range or a number",
    "genre": "choose one genre",
    "description": "description of the story",
    "start_tag": "the id of the first tag",
    "keywords": "a comma seperated list",
    "country": "use ISO 3166-1 alpha-2",
    "image": "a image that describe the story",
    "tag_types": "qr;gps;nfc;qr and nfc",
    "game_modes": "camera;quiz;none",
    "area": "where in the country",
    "language": "use ISO 639-1",
    "status": "draft;published;pending",
    "tags": {
      "tag id": {
        "title": "title shown in the actionbar",
        "description": "the text shown in the activity screen",
        "question": "textboxed used for a single question",
        "tag_type": "qr;nfc;gps;qr and nfc",
        "travel_button": "text on the orange button at the bottom",
        "options": {
          "": {
            "title": "",
            "method": "",
            "text": "",
            "next": ""
          }
        }
      },
      "": {
        "title": "",
        "description": "",
        "isEndpoint": ""
      }
    }
  }
}
````