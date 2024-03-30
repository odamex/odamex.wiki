Below is a list of line actions, sector actions, and Things supported in Odamex maps. Note that Odamex does not yet support UDMF, though this is planned for the future.

## Things
To-do.

# Doom/Boom Map Format

## Line Actions

| ACTION # | DESCRIPTION                                | TRIGGER       | FREQ.      | TAG? | FEATURE | NOTES                                                  |
| -------- | ------------------------------------------ | ------------- | ---------- | ---- | ------- | ------------------------------------------------------ |
| 1        | Door Open Wait Close                       | Use, Monster  | Repeatable | N    | Doom    |                                                        |
| 2        | Door Open Stay                             | Walk          | Once       | Y    | Doom    |                                                        |
| 3        | Door Close Stay                            | Walk          | Once       | Y    | Doom    |                                                        |
| 4        | Door Open Wait Close                       | Walk, Monster | Once       | Y    | Doom    |                                                        |
| 5        | Floor Raise to Lowest Ceiling              | Walk          | Once       | Y    | Doom    |                                                        |
| 6        | Crusher Start with Fast Damage             | Walk          | Once       | Y    | Doom    |                                                        |
| 7        | Stairs Raise by 8                          | Use           | Once       | Y    | Doom    |                                                        |
| 8        | Stairs Raise by 8                          | Walk          | Once       | Y    | Doom    |                                                        |
| 9        | Floor Raise Donut                          | Use           | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 10       | Lift Lower Wait Raise                      | Walk, Monster | Once       | Y    | Doom    |                                                        |
| 11       | Exit Level                                 | Use           | Once       | N    | Doom    |                                                        |
| 12       | Light Change to Brightest Adjacent         | Walk          | Once       | Y    | Doom    | Changes sector brightness to brightest adjacent sector |
| 13       | Light Change to Full Brightness            | Walk          | Once       | Y    | Doom    | Sets tagged sector brightness to 255                   |
| 14       | Floor Raise by 32                          | Use           | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 15       | Floor Raise by 24                          | Use           | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 16       | Door Close Wait Open                       | Walk          | Once       | Y    | Doom    |                                                        |
| 17       | Light Start Blinking                       | Walk          | Once       | Y    | Doom    |                                                        |
| 18       | Floor Raise to Next Higher Floor           | Use           | Once       | Y    | Doom    |                                                        |
| 19       | Floor Lower to Highest Floor               | Walk          | Once       | Y    | Doom    |                                                        |
| 20       | Floor Raise to Next Higher Floor           | Use           | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 21       | Lift Lower Wait Raise                      | Use           | Once       | Y    | Doom    |                                                        |
| 22       | Floor Raise to Next Higher Floor           | Walk          | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 23       | Floor Lower to Lowest Floor                | Use           | Once       | Y    | Doom    |                                                        |
| 24       | Floor Raise to Lowest Ceiling              | Shoot         | Once       | Y    | Doom    | Activated by hitscan weapons                           |
| 25       | Crusher Start with Slow Damage             | Walk          | Once       | Y    | Doom    |                                                        |
| 26       | Door Open Wait Close (Blue Key)            | Use           | Repeatable | N    | Doom    | Works for both key cards & skull keys.                 |
| 27       | Door Open Wait Close (Yellow Key)          | Use           | Repeatable | N    | Doom    | Works for both key cards & skull keys.                 |
| 28       | Door Open Wait Close (Red Key)             | Use           | Repeatable | N    | Doom    | Works for both key cards & skull keys.                 |
| 29       | Door Open Wait Close                       | Use           | Once       | Y    | Doom    |                                                        |
| 30       | Floor Raise by Shortest Lower Texture      | Walk          | Once       | Y    | Doom    |                                                        |
| 31       | Door Open Stay                             | Use           | Once       | N    | Doom    |                                                        |
| 32       | Door Open Stay (Blue Key)                  | Use           | Once       | N    | Doom    | Works for both key cards & skull keys.                 |
| 33       | Door Open Stay (Red Key)                   | Use           | Once       | N    | Doom    | Works for both key cards & skull keys.                 |
| 34       | Door Open Stay (Yellow Key)                | Use           | Once       | N    | Doom    | Works for both key cards & skull keys.                 |
| 35       | Light Change to 35                         | Walk          | Once       | Y    | Doom    | Sets tagged sector brightness to 35                    |
| 36       | Floor Lower to 8 above Highest Floor       | Walk          | Once       | Y    | Doom    |                                                        |
| 37       | Floor Lower to Lowest Floor                | Walk          | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 38       | Floor Lower to Lowest Floor                | Walk          | Once       | Y    | Doom    |                                                        |
| 39       | Teleport                                   | Walk, Monster | Once       | Y    | Doom    | Teleporter thing must be in tagged destination sector  |
| 40       | Ceiling Raise to Highest Ceiling           | Walk          | Once       | Y    | Doom    |                                                        |
| 41       | Ceiling Lower to Floor                     | Use           | Once       | Y    | Doom    |                                                        |
| 42       | Door Close Stay                            | Use           | Repeatable | Y    | Doom    |                                                        |
| 43       | Ceiling Lower to Floor                     | Use           | Repeatable | Y    | Doom    |                                                        |
| 44       | Ceiling Lower to 8 above Floor             | Walk          | Once       | Y    | Doom    | Ceiling acts as a crusher                              |
| 45       | Floor Lower to Highest Floor               | Use           | Repeatable | Y    | Doom    |                                                        |
| 46       | Door Open Stay                             | Shoot         | Repeatable | Y    | Doom    | Activated by hitscan weapons                           |
| 47       | Floor Raise to Next Higher Floor           | Shoot         | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 48       | Scroll Texture Left                        |               |            |      | Doom    |                                                        |
| 49       | Ceiling Lower to 8 above Floor             | Use           | Once       | Y    | Doom    | Ceiling acts as a crusher                              |
| 50       | Door Close Stay                            | Use           | Once       | Y    | Doom    |                                                        |
| 51       | Exit Level (goes to secret level)          | Use           | Once       | N    | Doom    |                                                        |
| 52       | Exit Level                                 | Walk          | Once       | N    | Doom    |                                                        |
| 53       | Floor Start Moving Up and Down             | Walk          | Once       | Y    | Doom    |                                                        |
| 54       | Floor Stop Moving                          | Walk          | Once       | Y    | Doom    |                                                        |
| 55       | Floor Raise to 8 below lowest ceiling      | Use           | Once       | Y    | Doom    | Ceiling acts as a crusher                              |
| 56       | Floor Raise to 8 below lowest ceiling      | Walk          | Once       | Y    | Doom    | Ceiling acts as a crusher                              |
| 57       | Crusher Stop                               | Walk          | Once       | Y    | Doom    |                                                        |
| 58       | Floor Raise by 24                          | Walk          | Once       | Y    | Doom    |                                                        |
| 59       | Floor Raise by 24                          | Walk          | Once       | Y    | Doom    | Changes flat texture to match destination              |
| 60       | Floor Lower to Lowest Floor                | Use           | Repeatable | Y    | Doom    |                                                        |
| 61       | Door Open Stay                             | Use           | Repeatable | Y    | Doom    |                                                        |
| 62       | Lift Lower Wait Raise                      | Use           | Repeatable | Y    | Doom    |                                                        |
| 63       | Door Open Wait Close                       | Use           | Repeatable | Y    | Doom    |                                                        |
| 64       | Floor Raise to Lowest Ceiling              | Use           | Repeatable | Y    | Doom    |                                                        |
| 65       | Floor Raise to 8 below lowest ceiling      | Use           | Repeatable | Y    | Doom    | Ceiling acts as a crusher                              |
| 66       | Floor Raise by 24                          | Use           | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 67       | Floor Raise by 32                          | Use           | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 68       | Floor Raise to Next Higher Floor           | Use           | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 69       | Floor Raise to Next Higher Floor           | Use           | Repeatable | Y    | Doom    |                                                        |
| 70       | Floor Lower to 8 above Highest Floor       | Use           | Repeatable | Y    | Doom    |                                                        |
| 71       | Floor Lower to 8 above Highest Floor       | Use           | Once       | Y    | Doom    |                                                        |
| 72       | Ceiling Lower to 8 above Floor             | Walk          | Repeatable | Y    | Doom    |                                                        |
| 73       | Crusher Start with Slow Damage             | Walk          | Repeatable | Y    | Doom    |                                                        |
| 74       | Crusher Stop                               | Walk          | Repeatable | Y    | Doom    |                                                        |
| 75       | Door Close Stay                            | Walk          | Repeatable | Y    | Doom    |                                                        |
| 76       | Door Close Stay Open                       | Walk          | Repeatable | Y    | Doom    |                                                        |
| 77       | Crusher Start with Fast Damage             | Walk          | Repeatable | Y    | Doom    |                                                        |
| 78       | Change Floor Texture and Effect to Nearest | Use           | Repeatable | Y    | Boom    | Changes flat texture and sector effect to nearest      |
| 79       | Light Change to 35                         | Walk          | Repeatable | Y    | Doom    | Sets tagged sector brightness to 35                    |
| 80       | Light Change to Brightest Adjacent         | Walk          | Repeatable | Y    | Doom    | Changes sector brightness to brightest adjacent sector |
| 81       | Light Change to Full Brightness            | Walk          | Repeatable | Y    | Doom    | Sets tagged sector brightness to 255                   |
| 82       | Floor Lower to Lowest Floor                | Walk          | Repeatable | Y    | Doom    |                                                        |
| 83       | Floor Lower to Highest Floor               | Walk          | Repeatable | Y    | Doom    |                                                        |
| 84       | Floor Lower to Lowest Floor                | Walk          | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 85       | Scroll Texture Right                       |               |            |      | Boom    |                                                        |
| 86       | Door Open Stay                             | Walk          | Repeatable | Y    | Doom    |                                                        |
| 87       | Floor Start Moving Up and Down             | Walk          | Repeatable | Y    | Doom    |                                                        |
| 88       | Lift Lower Wait Raise                      | Walk, Monster | Repeatable | Y    | Doom    |                                                        |
| 89       | Floor Stop Moving                          | Walk          | Repeatable | Y    | Doom    |                                                        |
| 90       | Door Open Wait Close                       | Walk          | Repeatable | Y    | Doom    |                                                        |
| 91       | Floor Raise to Lowest Ceiling              | Walk          | Repeatable | Y    | Doom    |                                                        |
| 92       | Floor Raise by 24                          | Walk          | Repeatable | Y    | Doom    |                                                        |
| 93       | Floor Raise by 24                          | Walk          | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 94       | Floor Raise to 8 below lowest ceiling      | Walk          | Repeatable | Y    | Doom    | Ceiling acts as a crusher                              |
| 95       | Floor Raise to Next Higher Floor           | Walk          | Repeatable | Y    | Doom    | Changes flat texture to match destination              |
| 96       | Floor Raise by Shortest Lower Texture      | Walk          | Repeatable | Y    | Doom    |                                                        |
| 97       | Teleport                                   | Walk, Monster | Repeatable | Y    | Doom    | Teleporter thing must be in tagged destination sector  |
| 98       | Floor Lower to 8 above Highest Floor       | Walk          | Repeatable | Y    | Doom    |                                                        |
| 99       | Door Open Fast Stay (Blue Key)             | Use           | Repeatable | Y    | Doom    |                                                        |
| 100      | Stairs Raise fast by 16                    | Walk          | Once       | Y    | Doom    |                                                        |
| 101      | Floor Raise to Lowest Ceiling              | Use           | Once       | Y    | Doom    |                                                        |
| 102      | Floor Lower to Highest Floor               | Use           | Once       | Y    | Doom    |                                                        |
| 103      | Door Open Stay                             | Use           | Once       | Y    | Doom    |                                                        |
| 104      | Light Change to Darkest Adjacent           | Walk          | Once       | Y    | Doom    | Changes sector brightness to darkest adjacent sector   |
| 105      | Door Open Fast Wait Close                  | Walk          | Repeatable | Y    | Doom    |                                                        |
| 106      | Door Open Fast Stay                        | Walk          | Repeatable | Y    | Doom    |                                                        |
| 107      | Door Close Fast Stay                       | Walk          | Repeatable | Y    | Doom    |                                                        |
| 108      | Door Open Fast Wait Close Fast             | Walk          | Once       | Y    | Doom    |                                                        |
| 109      | Door Open Fast Stay                        | Walk          | Once       | Y    | Doom    |                                                        |
| 110      | Door Close Fast                            | Walk          | Once       | Y    | Doom    |                                                        |
| 111      | Door Open Fast Wait Close Fast             | Use           | Once       | Y    | Doom    |                                                        |
| 112      | Door Open Fast Stay                        | Use           | Once       | Y    | Doom    |                                                        |
| 113      | Door Close Fast Stay                       | Use           | Once       | Y    | Doom    |                                                        |
| 114      | Door Open Fast Wait Close Fast             | Use           | Repeatable | Y    | Doom    |                                                        |
| 115      | Door Open Fast Stay                        | Use           | Repeatable | Y    | Doom    |                                                        |
| 116      | Door Close Fast Stay                       | Use           | Repeatable | Y    | Doom    |                                                        |
| 117      | Door Open Fast Wait Close Fast             | Use           | Repeatable | N    | Doom    |                                                        |
| 118      | Door Open Fast Stay                        | Use           | Once       | N    | Doom    |                                                        |
| 119      | Floor Raise to Next Higher Floor           | Walk          | Once       | Y    | Doom    |                                                        |
| 120      | Lift Lower Fast Wait Raise Fast            | Walk          | Repeatable | Y    | Doom    |                                                        |
| 121      | Lift Lower Fast Wait Raise Fast            | Walk          | Once       | Y    | Doom    |                                                        |
| 122      | Lift Lower Fast Wait Raise Fast            | Use           | Once       | Y    | Doom    |                                                        |
| 123      | Lift Lower Fast Wait Raise Fast            | Use           | Repeatable | Y    | Doom    |                                                        |
| 124      | Exit Level                                 |               |            |      | Doom    |                                                        |
| 125      | Exit Level (goes to secret level)          | Walk          | Once       | N    | Doom    |                                                        |
| 126      | Teleport (Monsters Only)                   | Monster       | Once       | Y    | Doom    |                                                        |
| 127      | Teleport (Monsters Only)                   | Monster       | Repeatable | Y    | Doom    |                                                        |
| 128      | Floor Raise to Next Higher Floor           | Walk          | Repeatable | Y    | Doom    |                                                        |
| 129      | Floor Raise Fast to Next Higher Floor      | Walk          | Repeatable | Y    | Doom    |                                                        |
| 130      | Floor Raise Fast to Next Higher Floor      | Walk          | Once       | Y    | Doom    |                                                        |
| 131      | Floor Raise Fast to Next Higher Floor      | Use           | Once       | Y    | Doom    |                                                        |
| 132      | Floor Raise Fast to Next Higher Floor      | Use           | Repeatable | Y    | Doom    |                                                        |
| 133      | Door Open Fast Stay (Blue Key)             | Use           | Once       | Y    | Doom    |                                                        |
| 134      | Door Open Fast Stay (Red Key)              | Use           | Repeatable | Y    | Doom    |                                                        |
| 135      | Door Open Fast Stay (Red Key)              | Use           | Once       | Y    | Doom    |                                                        |
| 136      | Door Open Fast Stay (Yellow Key)           | Use           | Repeatable | Y    | Doom    |                                                        |
| 137      | Door Open Fast Stay (Yellow Key)           | Use           | Once       | Y    | Doom    |                                                        |
| 138      | Light Change to 255                        | Use           | Repeatable | Y    | Doom    | Sets tagged sector brightness to 255                   |
| 139      | Light Change to 35                         | Use           | Repeatable | Y    | Doom    | Sets tagged sector brightness to 35                    |
| 140      | Floor Raise by 512                         | Use           | Once       | Y    | Doom    |                                                        |
| 141      | Crusher Silent Start with Slow Damage      | Walk          | Once       | Y    | Doom    | Crusher is silent and makes no sound.                  |

## Sector Actions
To-do.

# ZDoom (Hexen) Format

## Line Actions
To-do.

## Sector Actions
To-do.
