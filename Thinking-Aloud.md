The rust parts of Hub and Device may have enough overlap to be the *same* application, let's see...

### Device

 - Receives commands from server to install/update/remove scripts on the machine
 - Passes on network requests to local scripts (acts a proxy for scripts)
 - Database
  - Available scripts

### Hub

 - Administrator can install/update/remove scripts on the machine, automation would be useful for less advanced users installing automation scripts
 - Passes on network requests to remote devices (acts as a proxy for devices)
 - Database
  - Available devices
  - Users
  - Permissions
  - Logs?