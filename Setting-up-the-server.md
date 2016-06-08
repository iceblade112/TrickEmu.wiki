# Setting up the server

1. Clone the latest source.
2. Compile it. [[Instructions are here.|How-to-Build]]
3. Install and create a MySQL/MariaDB database called `trickemu` (or whatever you want).
4. Execute the SQL file in `SQL/trickemu.sql`.
5. Run a server of your choice (order doesn't matter) and then close it when the MySQL error shows.
6. Edit `TESettings.cfg`, which is in the working directory (the folder you started the server from).
7. Edit your `GameIP`, which is the public IP to the ChannelServer and GameServer. A database-based solution is coming soon. `127.0.0.1` works, as well.
8. Save and then run all 3 servers.
9. Edit the Chinese 0.50 client and log in as `gm001` with the password `111111`. Users are creatable in the `users` table of your database.

It sounds like a lot of work, but this is one of the easiest (game) servers to set up, ever.