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