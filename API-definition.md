Welcome to the car-agents wiki!

# API definition
## Search
`GET/ search?long=27.1&lat=31.2`

**Response**

`Content-Type: application/json`
```
[
  {
    time: timestamp,
    long: 27.1,
    lat: 31.3,
    id: "GFDSAHOFDSHAUFSAZFSAHFFHDSIAHDISAHIDJFDSKAJDSA",
    address: "TIZODOIHIDSHAUGIDSGAIDSAHODSGIDSAIUDSADSAOI",
  },
  {
    ...
  }
]
```

## Report
`POST/ report`

`Content-Type: application/json`
```
{
  time: timestamp,
  long: 27.1,
  lat: 31.3,
  id: "GFDSAHOFDSHAUFSAZFSAHFFHDSIAHDISAHIDJFDSKAJDSA",
  address: "TIZODOIHIDSHAUGIDSGAIDSAHODSGIDSAIUDSADSAOI",
}
```

**Response**

None

## Donate
`GET/ donate?address=FDSGALFGZUFDSDUSAFUDKSFADSADSADSA`

**Response**

None

