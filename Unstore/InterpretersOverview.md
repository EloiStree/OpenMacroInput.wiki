
Following command are the equivalent of a big emergy red button for the app🚨:
- `RED_BUTTON_EXIT` : Leave the application
- `RED_BUTTON_STOP` : Load an emergency empty scene 
- `RED_BUTTON_PAUSE` : Ask developer to pasue everything he can.
- `RED_BUTTON_UNPAUSE` : Ask developer Relanch what was paused.



### I: Macro

- macro:nameofthemacro
- macro:regexofthemacro
- macro:jomiofthemacro

See: [.stringtocommands](.stringtocommands) - [.regextocommands](.regextocommands)

### I: iid

- `i:42` Request an integer command.
- `ii:5:42` Request an index integer command.
- `iid:5:42:500` request and index integer command in 500 milliseconds.
- `iid:5:42:1785747112` request and index integer command at a unix seconds.
  - See [IID](https://github.com/EloiStree/IID) for the date format 
- `iidb:0:1037:100:0:2037:2000` request to press left in 100ms and release left at 2000 relative time to when the command is received on the device.
  - See Integer Builder for more information.

You can put in front:
- `int_udp:i:45` Send the integer to the UDP target you gave
- `int_ws:i:45` Send the integer on the WebSocket you connected to
- `int_mqtt:topic:i:45` Send the integer on the MQTT server you connected to with topic.
- `int_net_all:i:45` Send the integer to all the above when setup and connected.

You can write 
- `ni:` , `nii:` , `niid:` Equivalent of on all networks

### I: TBIO Text Byte IO

If you set up a Text Byte Client in your application,
it can use Mirror in Unity, Godot networking, Steam Networking,
or an MQTT, UDP, or WebSocket server.

The idea is to have a single connection to the server and send both text and bytes.

Be careful not to spam or DDoS the server, as this may result in being kicked or banned if such protection is implemented.
* `tbio:text: the text` — Sends the text on the text channel.
* `tbio:b58: the bytes as Base58` — Decodes the given Base58 text into bytes and sends them on the byte channel.
* `tbio:b64: the bytes as Base64` — Decodes the given Base64 text into bytes and sends them on the byte channel.
* `tbio:b01: 101010` — Converts the binary string (`1` and `0`) into a packed byte array and sends it on the byte channel.
* `tbio:iid: index value date` — Converts the given IID format into a byte array and sends it on the byte channel.


### I: JomiMacro

- jomimacro:nameofthefile

See: [.jomimacro](.jomimacro)

### I: DebugLog

- debuglog Text to display

### I: Time 

- In time|command

### I: Sound

With name:
- sound:shotplay:filename
- sound:play:filename
- sound:pause:filename
- sound:stop:filename

Without name:
- sound:switchpause
- sound:play
- sound:pause
- sound:stop

### I: Boolean

Value as: 1,true
- bool:nameoftheboolean:value
- boolswitch:nameoftheboolean

### I: Executable

- exefile:nameofthefile

### I: Screen Recorder

- screenrec:save:givenname
- screenrec:recover:givenname

### I: Key recorder

- keyrecord:saveasfile:filename
- keyrecord:play:name  
- keyrecord:playback
- keyrecord:save:name
- keyrecord:stop
- keyrecord:resume
- keyrecord:pause
- keyrecord:start

### I: Stacker

- stack:remove:name
- stack:append:name
- stack:clear:name
- stack:gonext:name
- stack:goprevious:name
- stack:do:name
- stack:doandgonext:name
- stack:doandgoprevious:name
- stack:moveat:name:5        
- stack:movetostart:name
- stack:movetoend:name
- stack:docurrent:name





### I: Looper

From file:
- loop:set:name:[true|false]
- loop:on:name
- loop:off:name
- loop:restart:name
- loop:time:name:value

Created on the fly:
- tloop:remove:name
- tloop:set:
- tloop:on:
- tloop:off:
- tloop:restart:
- tloop:time:
- tloop:create:
- tloop:createandstart:

### I: Copypast

- copypast:device:past
- copypast:device:copy
- copypast:device:cut
- copypast:device:file:filename
- copypast:jomi:file:filename

### I: Ricochet

- ricochet 30 45ms 800ms 1.5s 5.0: debuglog Hello


### I: Womi

- winkey:press:keyname
- winkey:release:keyname
- winkey:stroke:keyname
---------
# Legacy

### I: Wait

- Wait time command 
