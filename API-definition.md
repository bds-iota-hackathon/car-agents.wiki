Welcome to the car-agents wiki!

# API definition

## Customer

### Search
`GET/ search?long=27.1&lat=31.2&radius=1`

**Response**

`Content-Type: application/json`
```
[
  {
    status: "free" | "occupied",
    long: 27.1,
    lat: 31.3,
    owner: "GFDSAHOFDSHAUFSAZFSAHFFHDSIAHDISAHIDJFDSKAJDSA",
    address: "TIZODOIHIDSHAUGIDSGAIDSAHODSGIDSAIUDSADSAOI",
    price: 0.02
  },
  {
    ...
  }
]
```

### Pay
`GET/ pay?address=FDSGALFGZUFDSDUSAFUDKSFADSADSADSA`

**Response**

None

## Vendor
### Update Status
`GET/ updateStation?id=stationID&status=FREE`

**Response**

None


