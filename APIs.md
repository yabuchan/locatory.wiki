# API Description

### get sound list
```
* method: GET
* URL: http://SERVER_HOST/api/sounds
* Query Parameters:
lng: STRING (required)
lat: STRING (required)
activity: STRING (optional)
```
* EXAMPLE OF RESPONSE:
```
[{
    id: 'abc11111',
    description: 'Figure skate in Salt Lake Olympic',
    detailDescription: 'In 1986, Salt Lake Olympic was held at this place. figure skate here was most memorable. After the dead heat, John Brown won the game.',
    year: '1986',
    location: 'Salt Lake'
  }]
```

### launch sound
```
* method: GET
* URL: http://SERVER_HOST/api/sounds/launch/user_id/sound_id
* Query Parameters: NONE
```
* RESPONSE:
```
** Status Code: 200 (OK)
** Status Code: 500 (INTERNAL ERROR)
```
* Note: sound_id is equal to 'id' in 'get sound list'
* If you set 'none' for sound_id, the sound wiil be stopped. (e.g. http://SERVER_HOST/api/sounds/launch/user_id/none)
