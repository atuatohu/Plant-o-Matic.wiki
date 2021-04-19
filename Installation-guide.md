
Usually, **wiringPi** is pre-installed with standard Raspbian systems. To check this, run the following command in Terminal:
```
dpkg -s wiringpi
```
If it is not present, install it using:
```
sudo apt-get install wiringPi
```
For detailed instruction, visit this [page](http://wiringpi.com/download-and-install/).


To install **nginx** run the following command in Terminal:
```
sudo apt-get install nginx
```
Then, start the server with:
```
sudo /etc/init.d/nginx start
```
By default, NGINX puts a test HTML file in the web folder. 
This default web page is served when you browse to http://localhost/ on the board itself, or RPi's IP address from another computer on the network. 
To find the RPi's IP address, type ```hostname -I``` in the Terminal.

To install **CMake**, run the following command in Terminal:
```
sudo apt-get install cmake
```

To install **git**, run:
```
apt-get install git
```

Enable the **SPI** interface. This is needed for data communication between ADC (MCP3008) and Raspberry Pi. 
```
sudo raspi-config
```

<p>This will launch the raspi-config utility.</p> 
<p>There, select “Interfacing Options”. Highlight the “SPI” option and activate “&ltSelect&gt”.</p>
<p>After activating “&ltYes&gt” and rebooting RPi, the interface will be enabled.</p>

