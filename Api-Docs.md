## Authentication

**Registration (method POST)**

~~~~
https://api.goodsearch.com/api/users

~~~~
params:
```
{
  "first_name": firstName,
  "last_name": lastName,
  "email": user@test.com,
  "password": 123456
}
```

**Response**

```
{
  "user": {
    "id": 3796842,
    "uid": "51482033f298434c",
    "first_name": "slava",
    "last_name": "Kuzhar",
    "favorite_merchant_ids": [],
    "ordered_merchant_ids": [],
    "total_shop_donations": 0,
    "total_donations": 0,
    "gender": "unknown",
    "is_confirmed_member": false,
    "track_guid": "9D21E0A0-CB49-0134-68DD-3C764E0611FD",
    "age": 0
  },
  "session_token": "9e743c30-cb49-0134-6961-3c764e0611fd"
}
```
