# Send Event

Allow the clients to send a json as event that will trigger actions on other systems

**Base Url** : `http://your-eventhos-api-base-url.com`

- Request the right value to the eventhos administrator

**Endpoint** : `/event/send`

**Method** : `POST`

**Auth required** : Yes

**Permissions required** : none

## Request

To perform the request, are required url params, headers and a body

**url query params**

| name | type | sample value | description |
| :-- | :-- | :-- | :-- |
| event-identifier | [url query param](https://en.wikipedia.org/wiki/Query_string) | new-bomb-k736k3hiW7 | The unique event id generated at the event creation by the eventhos admin|

**headers**

| name | type | sample value | description |
| :-- | :-- | :-- | :-- |
| access-key | http header | **** | An access token related to the client|

**Body**

Any valid json

```json
{
  "id": 123,
  "jokeQuestion": "Why do submarines all run Linux?"
  "JokeAnswer": "Because, you can’t open Windows under water."
}
```

## Response

This is a fast response because, the server launch the processing in the background (async) and instantly give us a success response. Error in this layer should be rare. After the processing you could check the status in the [Events Log UI](https://github.com/usil/eventhos-web/wiki/ViewEventsLogsGuide)

```json
{
  "code": 200000,
  "message": "success"
}
```

**Response Fields Description**

| key | sample value | description    |
| :--- | :-- | :-- |
| code    | 200000 | code related to the received event  |
| message | success | string as message related to the code |

**Response codes**

| code   | description                                                |
| :------ | :---------------------------------------------------------- |
| 20000  | event was received successfully                             |
| 500000 | Not categorized error                                      |
| 400020 | Event Id is not a number or event Contract is not an array |
| 400011 | Client can not generate short live token                   |
| 400011 | Client can not generate short live token                   |
| 400024 | The event does not exist.                                  |
| 400004 | Client or user not found                                   |
| 400001 | Incorrect token                                            |
| 200310 | success, but no contracts exists for this event            |
| 200001 | option was created                                         |
