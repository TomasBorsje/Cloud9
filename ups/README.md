## UPS setup
Plug the UPS into the server with a USB cable. Then,

1. Install Network UPS Tools (NUT):
```sh
sudo apt install nut nut-server nut-client
```
2. Check it's detected:
```sh
lsusb
```
3. Edit the NUT config:
```sh
nano /etc/nut/nut.conf
```
and set `MODE=standalone` so NUT knows the UPS is directly connected to the server.

4. Edit NUT's UPS config:
```sh
sudo nano /etc/nut/ups.conf
```
and add:
```conf
[eaton5e]
    driver = usbhid-ups
    port = auto
    desc = "Eaton 5E UPS"
```

5. Update the NUT monitoring account:
```sh
sudo nano /etc/nut/upsd.users
```
and set
```conf
[upsmon]
    password = long_password_goes_here
    upsmon primary
```

6. Now update the UPS monitoring config:
```sh
sudo nano /etc/nut/upsmon.conf
```
and add the monitoring account:
```
MONITOR eaton5e@localhost 1 upsmon CHANGE_THIS_TO_A_LONG_PASSWORD primary
```

7. Test it by enabling the services and checking the UPS:
```sh
sudo systemctl enable --now nut-driver-enumerator.service
sudo systemctl enable --now nut-server.service
sudo systemctl enable --now nut-monitor.service
upsc eaton5e@localhost
```
You should see the UPS details like battery %, etc.

8. Now, update the upsmon config to set a shut down command:
```sh
sudo nano /etc/nut/upsmon.conf
```
and add:
```conf
SHUTDOWNCMD "/sbin/shutdown -h +0"
```
and restart just the upsmon service to apply the shutdown command, or restart all:
```sh
sudo systemctl restart nut-monitor.service
```
```sh
sudo systemctl restart nut-driver-enumerator.service nut-driver@eaton5e.service nut-server.service nut-monitor.service
```