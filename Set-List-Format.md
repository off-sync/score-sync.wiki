Set Lists are stored in a JSON based format.

```
{
  "title": <string>,
  "date": <date>,
  "sets": [
    {
      "blocks": [
        {
          "songs": [
            {
              "id": <guid>,
              "title": <string>,
              "artist": <string>,
              "key": <string>,
              "tempo": <int>
            }
          ]
        }
      ]
    }
  ]
}
```

Example:
```
{
  "title": "Wedding",
  "date": 2018-03-23T20:35:00,
  "sets": [
    {
      "blocks": [
        {
          "songs": [
            {
              "id": "",
              "title": "Let Me Entertain You",
              "artist": "Robbie Williams",
              "key": "E",
              "tempo": 125
            }
          ]
        }
      ]
    }
  ]
}
```