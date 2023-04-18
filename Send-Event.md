# Send Event

Allow the clients to send a json as event that will trigger actions on other systems

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/event/send`

**Method** : `POST`

**Auth required** : Yes

**Permissions required** : none

## Request

To perform the request, are required url params, headers and a body

**Request Fields Description**

| name | type | sample value | description |
| :-- | :-- | :-- | :-- |
| event-identifier | url query param. Params section in postman | new-bomb-k736k3hiW7 | The unique event id generated at the event creation by the eventhos admin|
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

```json
{
  "code": 200000,
  "message": "success"
}
```

**Response Fields Description**

| key     | value                        | description    |
| ------- | ---------------------------- | -------------- |
| code    | 200001                       | result code    |
| message | Token generated for client 1 | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description                                                |
| ------ | ---------------------------------------------------------- |
| 500000 | Not categorized error                                      |
| 400020 | Event Id is not a number or event Contract is not an array |
| 400011 | Client can not generate short live token                   |
| 400011 | Client can not generate short live token                   |
| 400024 | The event does not exist.                                  |
| 400004 | Client or user not found                                   |
| 400001 | Incorrect token                                            |
| 200310 | success, but no contracts exists for this event            |
| 200001 | option was created                                         |
