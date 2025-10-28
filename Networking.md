RaZ supports networking capabilities that can be used to build applications communicating over the network, such as a multiplayer game.

Networking is implemented using [Asio](https://think-async.com/Asio/) (the standalone version, without Boost).

> [!NOTE]
> At the time of writing, networking features do work but can't really be used for anything useful, as the only communication is basically echo features (the server replies the same data it received from clients). This will of course get better in time.