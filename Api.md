#### `POST: /api/register` - Registers a user

payload:
```
{ username: <username, password: <password> }
```
response:
```
handlebars redirect (see handlebars redirect wiki page)
```
----

#### `POST: /api/login` - Logs in a user for a configured time specified by `LOGIN_TTL` (via a cookie, ttl will default to 5 hours)
payload:
```
{ username: <username>, password: <password> }
```
response:
```
handlebars redirect` (see handlebars redirect wiki page)
```

----

#### `POST: /api/logout` - Logs out a user
payload:
```
{ username: <username> }
```
response:
```
handlebars redirect` (see handlebars redirect wiki page)
```

### NOTE: Any of the below endpoints trigger activity and will update the redis key corresponding to that persons username by resetting the redis ttl, inactivity of more than 10 mins (10 mins default, and can be configured via `ACTIVITY_TTL`)

----

#### `GET: /api/collection` - Gets all collections
response:
```
{
  collections: [
    {
      collection_id:
      {
        collection_name: <coll_name>,
        collection_description: <coll_description>,
        average_score: <av_score>,
        number_of_words: <no_words>
      }, ...
  ]
}
```

----

#### `GET: /api/collection/{collection_id}`
response:
```
{
  collection_id: <collection_id>,
  collection_name: <name>,
  collection_description: <coll_description>,
  words: [
    {
      direction: <'entode'/'detoen'>,
      source_word: '<word>',
      target_words: ['<word>', '<word>', ...],
      hint: '<hint>',
      attempts: n,
      correct_attempts: n
    }, ...
  ]
```

----

#### `POST: /api/collection` - create a new collection
payload: 
```
{ collection_name: '<collection_name>', collection_description: '<collection_description>' }
```
(validate that the collection name doesn't currently exist on the client side)
(Otherwise if the collection name already exists return 400)

response:
```
{
  message: 'New collection created',
  info: { created: true }
}
```

----

#### `PUT: /api/collection/{collection_id}` - Edit an existing collection
payload:
```
{
  collection_id: '<collection_id>',
  updates: {
    collection_name: 'string',
    collection_description: 'string',
    new_words: [
      {
        ... all word fields required
      }, ...
    ],
    update_words: [
      {
        word_id: {
          ... fields to update
        }
    ],
    delete_words: ['<word_id>', ...]
  }
}
```
(updates object keys are not all required)
(Bad payload will respond with 400 error, ensure to validate on client side)

response:
```
{
  message: 'Collection has been updated',
  info: { updated: true }
}
```

----

#### `DELETE: /api/collection/{collection_id}` - Delete a collection
response:
```
{
  message: 'Collection has been deleted',
  info: { deleted: true }
}
```

----

#### `PUT: /api/result/{collection_id}` - Updates a collections results
payload:
```
{
  collection_id: '<collection_id>',
  words: {
    word_id: {
      attempts: n,
      correct_attempts: n,
      hint: '<hint>'
    }, ...
  }
}
```

response:
```
{
  message: 'Collection results updated',
  info: { updated: true }
}
```

----

#### `PUT: /api/settings` - Updates the user settings

payload:
```
{
  decrease_per_hour: n,
  decrease_per_day: n,
  correct_answer_increase: n,
  incorrect_answer_decrease: n
}
```

response:
```
{ message: 'Settings updated', info: { updated: true } }
```