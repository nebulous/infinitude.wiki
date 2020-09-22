Here's a quick tutorial to install infinitude on home assistant:
1) Install the "portainer" add on
2) Launch Portainer
2) Navigate to Containers -> Add Container
3) Enter nebulous/infinitude:latest for the "Image"
4) Click "Network" under "Advanced container settings" and change the network type to "host"
5) Click "Restart Policy" and set it to "Unless Stopped"
6) Click "Deploy the Container"
7) Set the proxy address on your thermostat to the IP address of Home Assistant. Set the port to 3000
8) Navigate to http://ip.of.homeassistant:3000 and verify that infinitude is running and that you can see your thermostat state
9) Install the this custom component: https://github.com/MizterB/homeassistant-infinitude
10) Set your configuration.yaml in HA to point at localhost port 3000, it should look something like this:
```
climate:
  - platform: infinitude
    host: localhost
    port: 3000
    zone_names:
      - ZONE 1
```
11) Reboot. Verify that you can now control your thermostat from Home Assistant.