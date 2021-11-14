# Installation (nodejs and nodered at once!): 
## pi zero installation
get latest node version for armv6:
pizero nodejs: https://hassancorrigan.com/blog/install-nodejs-on-a-raspberry-pi-zero/


## nodejs and nodered installation at once/oneliner!): 
https://projetsdiy.fr/installer-node-red-raspbian-jessie-lite-raspberry-pi-zero-w/

This can take 20-30 minutes on the slower Pi versions - please wait.
- Stop Node-RED                       
- Remove old version of Node-RED       
- Remove old version of Node.js        v10
- Update Node.js LTS                     Node v12.19.0   Npm 6.14.8
- Clean npm cache                     
- Install Node-RED core
- Move global nodes to local
- Install extra Pi nodes
- Npm rebuild existing nodes
- Add shortcut commands
- Update systemd script

# Nodered:
https://projetsdiy.fr/debuter-node-red-raspberry-pi-installation-autostart/

# Monitoring (always-on):
pm2 installation and startup: https://pm2.keymetrics.io/docs/usage/quick-start/

pm2:
https://dev.to/bogdaaamn/run-your-nodejs-application-on-a-headless-raspberry-pi-4jnn
https://medium.com/@mackenzie.sampson/use-pm2-to-manage-your-node-apps-and-keep-them-online-24-7-1a2e43feb2d6