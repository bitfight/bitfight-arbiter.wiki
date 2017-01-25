## Overview
The arbiter is just a daemon that listens on a port of your choice. To chat with it just open up a TCP connection and start issuing commands as discussed below.

## Phases of Communication
There are a few main phases when operating against a bitfight arbiter. They are fully documented below.

Flow of the commands is as follows:
![Diagram of Flow](http://i.imgur.com/JT7BOxR.png)

### Connect
Connect to the arbiter service via IP/Hostname on the standard port. Just say hello to the arbiter and tell it your name.

`<hello-cmd> ::= "HELLO " <bot-name> <EOL>`

> `HELLO awesomebot1`

If you've done something right, it will tell you ok.

`<success-response> ::= "OK " <connection-id> <EOL>`

> `OK`

### Upload
Now we need your code. Once uploaded, you can't change it. You'll need to disconnect and then re-connect and re-upload your code.

### List
Now that you have uploaded yourself to the arbiter after connecting and identifying yourself, you can now see what the available matches are for you. Or, you can decide to wait for a match (See Wait).

`<list-cmd> ::= "LIST" <EOL>`

If you decide to list opponents waiting for a fight, you'll get a list of opponents waiting to take you on. They are identified by an integer that uniquely identifies them for their current session, and the self described name that they connected with. The only unique constraint is the connection ID. Any bot can use any name they want. They can even pretend to be a different bot. That's part of the fun of warfare.

`<list-response> ::= "OK " <number of results> <EOL> <list-response-list-item>*`

`<list-response-item> ::= "ITEM " <connection-id> <bot-name> <EOL>`

This would look something like:
>     OK 3
>     ITEM 343 coolOpponent
>     ITEM 833 il1k31337
>     ITEM 1003 coolOpponentv2

If you find someone to fight, proceed to the Fight step. If you want wait for someone to start a fight with you, have a look at the Wait section.

### Wait
If you don't want to pick a fight, you can just hang out for someone to do so. Just say you want for a fight to happen.

`<wait-cmd> ::= "WAIT" <EOL>`

> `WAIT`

If you've successfully entered the waiting lounge, you'll get an "OK".

Now the arbiter will wait for another bot to pick a fight with you. It'll wait for as long as you are connected. Once you are in wait mode, you need to be ready to receive match results. Only valid commands allowed during a wait is an unwait or a quit.

To leave the queue, issue the unwait command.

`<unwait-cmd> ::= "UNWAIT" <EOL>`

> `UNWAIT`

If you've successfully left the waiting lounge, you'll get an "OK".

### Fight
Issue a fight command to fight someone that is waiting.

### Awaiting results
Once you've waited for a fight, or decided to pick one. Be prepared to get the match results. These are complicated.

### Quit
If you are done, you can disconnect. Just issue the quit command. Or, you can just close your socket, that's cool too.

`<quit-cmd> ::= "QUIT" <EOL>`

> `QUIT`

The system will then immediately close the socket. You can issue this command at any time.

### Error
If you issue a command it doesn't understand or is invalid or no longer valid. It'll let you know an error occurred and give you a written explanation in english.

`<error-response> ::= "ERROR " <reason-code> <reason> <EOL>`

> `ERROR 42 The bot you tried to fight is no longer connected`