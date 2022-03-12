# Networking model
* We use TCP for all data.
* Each game has a single server, with a number of clients connected to it.
* We'll use custom networking structs. All serialisation is unittested using `void operator==(...) = default;`.
* There will be no compatibility between different game versions.

# Security model
We won't focus on security for now. This means data will be send over the internet unencrypted. If the CIA, KGB or your little brother wants to know what we do in game, they can probably figure this out. In the future we might implement SSL certificate support or Diffie Hellman but for now, we first want a running game.

Never assume the data send over the network is correct. For example, don't index arrays using data from the internet.

The server may trust the client up to some point. We rather spend time developing cool game-play than worry how people might cheat. That said, message verification should be done if it is easy to implement.