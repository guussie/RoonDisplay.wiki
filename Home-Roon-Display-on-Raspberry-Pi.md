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

### Set up

Create an SD card with DietPi.

Set up DietPi on the Raspberry Pi following online instructions.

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




