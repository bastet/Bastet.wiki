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

## Overlap

There is significant conceptual overlap between these applications. The application can likely be exactly the same application, with the device instances simply not running any user/permissions management in their local databases (most likely implemented as them only having one single user, with all permissions, this is the identity the server sends requests as after it has validated them).