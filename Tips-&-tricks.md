# Playlist looping
By default, mpv doesn't offer a key bind to toggle playlist looping. Consider adding the following to your `input.conf`:
```
$your_keybind cycle-values options/loop-playlist inf no
```
See the [reference](https://mpv.io/manual/master/#input-conf) for more information.