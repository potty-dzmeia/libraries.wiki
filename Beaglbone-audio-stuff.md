### Play mp3 files with ffmpeg
 * Takes around 14% processor time: `ffmpeg -i beethoven.mp3 -f alsa "default:CARD=Device" -re -vol 100` 
   
### Play mp3 files with mplayer2
 * Takes around **45%** processor time: `mplayer -ao alsa:device=default=Device beethoven.mp3`