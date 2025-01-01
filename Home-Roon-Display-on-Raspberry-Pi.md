Welcome to the RoonDisplay wiki!

This Wiki describes how to set up a Raspberry Pi 4 as a Roon Display, with a few additions:

- Roon Display
- HomeKit integration
- Dashboard for when no music is playing
- Integration for when a turntable is playing

Requirements:

- Raspberry Pi 4
- 7 inch DSI display for Raspberry Pi (AliExpress)
- DietPi
- With (a lot of) help from Claude.ai
- Optional: a BMP280 sensor or other temperature sensor

### Set up

Create an SD card with DietPi.

Set up DietPi on the Raspberry Pi following online instructions. Make sure to enable I2C. Optionally activate Bluetooth.

Setting up WiFi will reduce the number of cables.

Enable the Pi's backlight service by adding this line to /boot/config.txt:

    dtoverlay=rpi-backlight

If you later want to connect a speaker or microphone, you also have to enable audio.

ssh into your Pi with the root account.

    apt update
    apt install chromium-browser x11-xserver-utils unclutter xorg lightdm openbox accountsservice

Create a startup script:

    nano /usr/local/bin/start-chromium.sh

Paste the following code:

    #!/bin/bash
    sleep 10
    export DISPLAY=:0
    xset -dpms
    xset s off
    xset s noblank
    unclutter &
    chromium-browser --kiosk --disable-gpu --no-sandbox --no-first-run http://localhost:8080

Make it executable:

    chmod +x /usr/local/bin/start-chromium.sh

Create the service file:

    nano /etc/systemd/system/chromium-kiosk.service

Add this content:

    [Unit]
    Description=Chromium Kiosk
    After=lightdm.service
    Wants=lightdm.service
    
    [Service]
    Type=simple
    User=kiosk
    Environment=DISPLAY=:0
    Environment=XAUTHORITY=/home/pi/.Xauthority
    ExecStart=/usr/local/bin/start-chromium.sh
    Restart=on-failure
    RestartSec=5
    
    [Install]
    WantedBy=multi-user.target

Configure auto-login in lightdm:

    nano /etc/lightdm/lightdm.conf

Add these lines:

    [Seat:*]
    autologin-user=kiosk
    autologin-user-timeout=0
    user-session=openbox

Enable and start the services:

    systemctl enable lightdm
    systemctl enable chromium-kiosk
    systemctl start lightdm
    systemctl start chromium-kiosk

Create a kiosk user:

    useradd -m kiosk
    passwd kiosk  # Set a simple password

Create the lightdm data directory:

    mkdir -p /var/lib/lightdm/data
    chown lightdm:lightdm /var/lib/lightdm/data

Install policy kit:

    apt install policykit-1 dbus-x11

Update permissions:

    chown -R kiosk:kiosk /usr/local/bin/start-chromium.sh

Restart everything:

    systemctl daemon-reload
    systemctl restart lightdm
    systemctl restart chromium-kiosk

You should now see the Chrome kiosk, but it will not yet be showing the Roon information on your screen.

### Adding screen control for HomeKit

    apt install libraspberrypi-bin
    apt install raspberrypi-ui-mods

Create the following script:

    nano /usr/local/bin/display-control.sh

Add this content:

    #!/bin/bash
    
    BRIGHTNESS_FILE="/sys/class/backlight/rpi_backlight/brightness"
    
    fade_display() {
        local start=$1
        local end=$2
        local steps=50  # More steps for smoother transition
        local sleep_time=0.02  # Shorter time between steps for smoother fade
        local step_size=$(( ($end-$start)/$steps ))
        
        for i in $(seq $start $step_size $end); do
            echo $i > $BRIGHTNESS_FILE
            sleep $sleep_time
        done
        
        # Ensure we reach the exact target value
        echo $end > $BRIGHTNESS_FILE
        
        if [ $end -eq 0 ]; then
            vcgencmd display_power 0
        fi
    }
    
    # Read current brightness
    read_brightness() {
        cat $BRIGHTNESS_FILE
    }
    
    case "$1" in
        off)
            current=$(read_brightness)
            fade_display $current 0
            ;;
        on)
            vcgencmd display_power 1
            fade_display 0 255
            ;;
        *)
            echo "Usage: $0 {on|off}"
            exit 1
            ;;
    esac

Note: if you are using an older version of Raspberry Pi, this may not work because this script provides Smoot fading only on hardware that supports this functionality

Make it executable:

    chmod +x /usr/local/bin/display-control.sh

Permissions:

    chmod 777 /sys/class/backlight/rpi_backlight/brightness

You can now control the display with:

    /usr/local/bin/display-control.sh off  # Turn display off
    /usr/local/bin/display-control.sh on   # Turn display on


***

Install the BMP280 temperature sensor:

Connect the BMP280 pins to your Raspberry Pi:

    VCC/VIN → 3.3V (Pin 1)
    GND → Ground (Pin 6)
    SCL → GPIO 3/SCL (Pin 5)
    SDA → GPIO 2/SDA (Pin 3)

![image](https://github.com/user-attachments/assets/8da6fc58-c25d-481c-b327-daf78837c60d)

    apt install python3-pip i2c-tools
    pip3 install adafruit-circuitpython-bmp280

To check if the sensor is properly connected you can run:

    sudo i2cdetect -y 1

Basic pythons script for reading temperature and pressure:

    import board
    import adafruit_bmp280
    import time
    
    # Initialize I2C
    i2c = board.I2C()  # uses board.SCL and board.SDA
    bmp280 = adafruit_bmp280.Adafruit_BMP280_I2C(i2c)
    
    while True:
        print("\nTemperature: %0.1f °C" % bmp280.temperature)
        print("Pressure: %0.1f hPa" % bmp280.pressure)
        time.sleep(2) 


***
Install Webhooks in HomeBridge or Hoobs.

Configure the plugin with the following json entry:

    {
        "switches": [
            {
                "id": "roon_display",
                "name": "Roon Display",
                "on_url": "http://x.x.x.x:8080/display/on",
                "off_url": "http://x.x.x.x:8080/display/off"
            }
        ]
    }

Replace x.x.x.x with the IP address of your HomeBridge server.




