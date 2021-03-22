Anticrash logic is an automated system to prevent clunky re-joining of crashed players back to their team. 

## Server

Has a memory system running in cycle each 5 seconds.

*   Each 5 seconds:
    *   Data of each player is saved into a HashMap variable:
        *   PositionASL
        *   Direction
        *   Complete loadout information
        *   Timestamp (diag\_tickTime) of last update

Server waits until it's queried by a client using fnc\_queryAnticrash supplying object variable.

*   fnc\_queryAnticrash
    *   Retrieves relevant data from the memory HashMap
    *   Determines the length between current time and saved last update time
    *   When the delay since the last update is more than 10 minutes:
        *   Sends query to each zeus (hint) - informing them about crashed player
    *   Otherwise:
        *   Sends relevant data back to querying client

## Client

Everytime is the mission launched (JIP or nonJIP), client queries the server using the fnc\_queryAnticrash function.

Client waits until it's queried by a server using fnc\_surviveAnticrash supplying data about last known whereabouts and loadout of the player. Player is then teleported to his last location with his last known loadout.

## Zeus query

If the delay since the client crash is bigger than 10 minutes - a query is sent to every zeus informing them about a crashed player waiting to be resolved.

A same logic is called as when player pings their zeus, so a fast teleport to player is available to zeuses by pressing SPACE.