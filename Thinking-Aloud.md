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

Currently the device repo contains code for auto installing software (any software, relying on any package, which does anything). This is intended to be used on devices for automatically installing small pieces of software to interact with local hardware in a user friendly way, and eventually to supervise the applications and restart them. This code would also be useful on the hub, for installing automation scripts which control the smart house.

#### Advantage

The advantage of doing this is obviously that we only have one single codebase to maintain! process supervision/management, local request proxying, database management all only have to be done once.

#### Disadvantage

The software on devices probably becomes a little more weighty as it will support some unused features. Size of binary is probably not a significant concern when we are aiming for full linux running on the nodes. This may make a unikernel approach harder in the future, but that's a pi-in-the-sky idea anyway.

## Proposal

Remove the Device repo and merge all the work into hub. Devices with a full linux install (e.g. RPi0) run an instance of hub with a different configuration to the server (e.g. different user setup, more automated setup, no UI served or even installed).

## Other Devices

How do other devices fit into this? i.e. any old home automation device you can buy off the shelf which does not run linux! No different to before - when the hub receives a requests for a device it process it through a translator. If the device is running bastet software we just pass the request on directly and the translator does nothing. But if the device is more limited the translator does whatever is necessary to make the request work (e.g. translate to CoAP).