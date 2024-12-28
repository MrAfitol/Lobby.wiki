## Description
This parameter is used to create your own lobby, for example in rooms that are always in **different positions**.

## Explanation
`room_name_type` - RoomName type, list of room name [here](https://github.com/MrAfitol/Lobby/wiki/RoomName) and [here](https://github.com/MrAfitol/Lobby/wiki/More-room-names).

`offset_x` - position x in room.

`offset_y` - position y in room.

`offset_z` - position z in room.

`offset` - 0,0,0 = center of room.

`rotation_x` - rotation x in room.

`rotation_y` - rotation y in room.

`rotation_z` - rotation z in room.

```
custom_room_locations:
- room_name_type: RoomName
  offset_x: 0
  offset_y: 0
  offset_z: 0
  rotation_x: 0
  rotation_y: 0
  rotation_z: 0
```