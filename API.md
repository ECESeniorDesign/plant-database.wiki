## Authentication API

### POST /api/token

Request a token to allow access to secured functions.

#### Status Codes

200 on success

403 on invalid credentials

#### Example Required Payload

Using a username/password pair

```
{
  "user": {
    "username": "user",
    "password": "password"
  }
}
```

Using an existing token

```
{
  "token": "exiting token"
}
```

#### Example Return Payload (on success)

```
{
  "token": "token"
}
```

## Plant API

### GET /api/plants

List plants in the plant database.

#### Status Codes

200 on success

#### Example Return Payload (on success)

```
[
  {
    "water_tolerance":0.05,
    "water_ideal":0.45,
    "updated_at":"2016-04-24T18:30:31Z",
    "temperature_tolerance":15.0,
    "temperature_ideal":75.0,
    "photo_url":"http://mardeross.com/wp-content/uploads/Daffodil_IceFollies.png",
    "name":"Daffodil",
    "maturity":42,
    "light_tolerance":300.0,
    "light_ideal":850.0,
    "inserted_at":"2016-04-19T01:50:24Z",
    "id":6,
    "humidity_tolerance":10.0,
    "humidity_ideal":40.0
  },
  {
    "water_tolerance":0.05,
    "water_ideal":0.5,
    "updated_at":"2016-04-24T18:30:40Z",
    "temperature_tolerance":15.0,
    "temperature_ideal":70.0,
    "photo_url":"http://www.sickelmoreflowers.com/images/flowers/white_tulips.png",
    "name":"Tulip",
    "maturity":42,
    "light_tolerance":100.0,
    "light_ideal":1.0e3,
    "inserted_at":"2016-04-18T16:38:52Z",
    "id":5,
    "humidity_tolerance":15.0,
    "humidity_ideal":35.0
  }
]
```

### GET /api/plants/:id

Get information on plant with `id` == `:id`

#### Status Codes

200

#### Return Payload (on success)

```
{
  "water_tolerance":0.05,
  "water_ideal":0.5,
  "updated_at":"2016-04-24T18:30:40Z",
  "temperature_tolerance":15.0,
  "temperature_ideal":70.0,
  "photo_url":"http://www.sickelmoreflowers.com/images/flowers/white_tulips.png",
  "name":"Tulip",
  "maturity":42,
  "light_tolerance":100.0,
  "light_ideal":1.0e3,
  "inserted_at":"2016-04-18T16:38:52Z",
  "id":5,
  "humidity_tolerance":15.0,
  "humidity_ideal":35.0
}
```

#### Return Payload (if no plant)

```
null
```

### POST /api/plants/compatible

Get information on plants compatible with passed plants

#### Status Codes

200

#### Example Required Payload

```
{
  "ids": [1, 2]
}
```


#### Return Payload (on success)

```
[
  {
    "water_tolerance":0.05,
    "water_ideal":0.45,
    "updated_at":"2016-04-24T18:30:31Z",
    "temperature_tolerance":15.0,
    "temperature_ideal":75.0,
    "photo_url":"http://mardeross.com/wp-content/uploads/Daffodil_IceFollies.png",
    "name":"Daffodil",
    "maturity":42,
    "light_tolerance":300.0,
    "light_ideal":850.0,
    "inserted_at":"2016-04-19T01:50:24Z",
    "id":6,
    "humidity_tolerance":10.0,
    "humidity_ideal":40.0
  },
  {
    "water_tolerance":0.05,
    "water_ideal":0.5,
    "updated_at":"2016-04-24T18:30:40Z",
    "temperature_tolerance":15.0,
    "temperature_ideal":70.0,
    "photo_url":"http://www.sickelmoreflowers.com/images/flowers/white_tulips.png",
    "name":"Tulip",
    "maturity":42,
    "light_tolerance":100.0,
    "light_ideal":1.0e3,
    "inserted_at":"2016-04-18T16:38:52Z",
    "id":5,
    "humidity_tolerance":15.0,
    "humidity_ideal":35.0
  }
]
```

If nothing is compatible

```
[]
```

## Notification API

### POST /api/notify

Send notification to users.

#### Status Codes

200 on success

403 if invalid token

#### Example Required Payload

Email messages have the `title` field as the subject, and the `message` field as the body.
iOS push notifications only have the `title` as the body.

```
{
  "token": "token",
  "title": "Notification Title",
  "message": "Notification Body"
}
```

### POST /api/devices

Add device to list of devices to be notified for user identified by token.

#### Status Codes

200 on success

403 if invalid token

#### Example Required Payload

```
{
  "token": "token",
  "device_id": "device id"
}
```

### POST /api/notification_settings

View or update notification settings of user identified by token.

#### Status Codes

200 on success

403 if invalid token

#### Example Required Payload (to view)

```
{
  "token": "token"
}
```

#### Example Required Payload (to update)

```
{
  "token": "token",
  "email": true,
  "push": false
}
```

#### Return Payload (on successful view)

```
{
  "email": true,
  "push": false
}
```
