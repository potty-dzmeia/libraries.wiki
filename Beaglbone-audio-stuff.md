#### Play mp3 files with ffmpeg
 * Write: `ffmpeg -i beethoven.mp3 -f alsa "default:CARD=Device" -re -vol 100` 
   * Takes around 14% processor time:
   
#### Play mp3 files with mplayer2 
 * Install **mplayer** (not mplayer2!) 
 * Write: `mplayer -ao alsa:device=default=Device beethoven.mp3`
  * Takes around **45%** processor time: 

#### Play mp3 files with mpg321 
 * Istall **mpg321**
 * Write: `???` 
   * Takes around ???% processor time:


#### Play mp3 files with mpg321 
 * Write: `aplay -D hw:1,0 vardar.wav `

#### Text to speech with pico2wave 
 * Create the .wav file by: `pico2wave -w=./test1.wav "5  Volt BAttery voltage is low!"`
 * Play the file mplayer test1.wav
