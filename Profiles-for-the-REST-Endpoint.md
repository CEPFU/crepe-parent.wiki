A simple profile for the REST endpoint is displayed below. What is important are the `@class` attributes, since the deserializer needs them to match the abstract classes (operators and notifications) to actual instances. Currently, the endpoint constructs an Ionic.io push notification from the given info (userId, appId, name) and the private API key saved in its own source code.

Additionally, the application can specify its own notifications in the `notifications` property.

```json
{
  "name": "ABC",
  "id": 1,
  "appId": "4d480ee7",
  "userId": "c18e63d6-2c8d-4656-b74f-728e4d4825c6",
  "location": {
    "accuracy": 28,
    "position": {
      "latitude": 52.453549699999996,
      "longitude": 13.290258699999999
    },
    "timestamp": 1445854468809
  },
  "profile": {
    "rule": {
      "@class": "JSONAnd",
      "ofOperands": [
        {
          "@class": "JSONMatchToStation",
          "toStation": 67,
          "matchOperator": {
            "@class": "JSONLessEqual",
            "attribute": "humidity",
            "toObject": 17
          }
        }
      ]
    },
    "notifications": [
      {
        "@class": "JSONIonicPushNotification",
        "userId": "0dec6bd8-6611-4213-9a18-7ce0ae11fa61",
        "privateApiKey": "<ionic private API key>",
        "appId": "4d480ee7",
        "message": "This is a test notification!"
      }
    ]
  }
}
```

