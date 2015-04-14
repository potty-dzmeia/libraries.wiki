* On Beaglebone - install the following packages:
 * **libjpeg8-dev** - Development files for the IJG JPEG library
 * **imagemagick** - image manipulation programs 
 * **libv4l-dev** - Collection of video4linux support libraries (development files)
 
* On Beaglebone - **install** MJPG-streamer 
 * download it `wget https://github.com/shrkey/mjpg-streamer/raw/master/mjpg-streamer.tar.gz` 
 * unzip: `tar -xvf ./mjpg-streamer.tar.gz`
 * make: `sudo make install` 
   * result is:   
   `install --mode=755 mjpg_streamer /usr/local/bin`  
   `install --mode=644 input_uvc.so output_file.so output_udp.so output_http.so input_testpicture.so input_file.so /usr/local/lib/`  
   `install --mode=755 -d /usr/local/www`  
   `install --mode=644 -D www/* /usr/local/www`  

* On Beaglebone **start** MJPG-streamer 
  `./mjpg-streamer/mjpg_streamer -i "./mjpg-streamer/input_uvc.so -d /dev/video0 -f 30 -r 1280x720" -o "./mjpg-streamer/output_http.so -p 8090 -w ./mjpg-streamer/www"`

* On PC visit the website  
  `http://<IP-address>:8090`