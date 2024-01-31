> [!IMPORTANT]
> At the moment, Xbox Gamepass/Xbox Console players will not be able to join a dedicated server.
>
> They will need to join players using the invite code and are limited to sessions of 4 players max.

## How to setup the server

If you are looking for extra help setting up your server, check out the guide I wrote: 

- https://tice.tips/containerization/palworld-server-docker/

If you are looking to run the server without Docker check out this guide:

- https://tice.tips/gaming/palworld-server/

## Starting the server

use `docker compose up -d` to start the server in the background

## Stopping the server

use `docker compose stop` to stop the server

use `docker compose down --rmi all` to stop and remove the server and remove the docker image from your computer