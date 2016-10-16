#### `POST: /api/register` - Registers a user

payload:
```
{ username: <username, password: <password> }
```
response:
```
handlebars redirect` (see handlebars redirect wiki page)
```
----

#### `POST: /api/login` - Logs in a user for a configured time specified by `LOGIN_TTL` ( will default to 5 hours)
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
        average_score: <av_score>,
        number_of_words: <no_words>
      }, ...
  ]
}
```

----

#### `GET: /api/collection/cID`
response:
```
{
  collection_id: <collection_id>,
  collection_name: <name>,
  words: [
    {
    }
  ]
```

----

#### `POST: /api/collection/edit` - create a new collection

----
#### `PUT: /api/collection/edit/cID` - Edit an existing collection

----

#### `DELETE: /api/collection/cID` - Delete a collection

----

#### `PUT: /api/collection/result/cID` - Updates a collections results

----

(cID means a collections unique ID)