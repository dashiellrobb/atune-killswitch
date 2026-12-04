# Atune kill switch

Atune checks `killswitch.json` at most once a day. To switch a data provider off (for example if its
operator asks), add it with a message shown to users:

```json
{"disabled": {"overpass": "Paused at the request of the instance operator."}}
```

Provider ids: `nominatim`, `overpass`, `aws_terrain_tiles`, `natural_earth`.
Remove the entry to switch it back on. Malformed JSON is ignored (Atune keeps the last good copy).
