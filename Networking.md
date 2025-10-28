RaZ supports networking capabilities that can be used to build applications communicating over the network, such as a multiplayer game.

Networking is implemented using [Asio](https://think-async.com/Asio/) (the standalone version, without Boost).

> [!NOTE]
> At the time of writing, networking features do work but can't really be used for anything useful, as the only form of communication is basically echoing (the server replies the same data it receives from clients). This will of course get better in time.