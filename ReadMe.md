# 1. Serial Read

Arduino output:

```json
    {

    }
```

# 2. Orbit controller api functions

## 1. Motor kontrol
`move_forward(distance: float[m])`

`move_backward(distance: float[m])`

`turn_right(angle: int[degree])`

`turn_left(angle: int[degree])`

`set_rpm(rpm: list[left_rpm, right_rpm][rpm])`

`set_speed(speed: list[left_motor, right_motor][m/s])`

`set_position(position: list[left_motor, right_motor][turns])`

`stop_motor()`

## 2. Arduino mega control
`set_rgb(rgb: list[r,g,b][int])`

`set_led_animation(animation_type: int, rgb_color: list[r,g,b][int])`

`head_calibration()`

`set_head_pose(pose: list[x_pose, y_pose][int])`

## 3. Arduino mega read
`distance_value() -> distance: float`

`ldr_value() -> ldr: float`

`rfid_value() -> rfid_code: string`

`line_follower() -> line_follower: list[5]`


## 4. Face control

`change_face(face_id: FACE_ID)`

## 5. Play Sound

`speech_to_text(text: string)`

`play_sound(sound_str: base64)`

`play_song(song_name: string)`