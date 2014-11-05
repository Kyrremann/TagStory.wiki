Since we've added a simple site for creating new stories, we also started working on an API for downloading stories from the internet. **Be aware that the URL's may change without further notice, as it is experimental development.**

For now you can only retrieve a JSON over stories that exists, but more will come.

To retrieve a list of stories, just HTML GET this URL:
`http://tagstory.herokuapp.com/stories/json`

As it's running on a free version of Heroku, it will sometimes be very slow, as they are putting the node into sleep mode when it is not used for a time.