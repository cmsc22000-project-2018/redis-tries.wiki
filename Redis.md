# Setting Up
## Installation
1. First download Redis either from the [redis.io](https://redis.io/) website or from this special link that always directs you to the latest version of Redis: http://download.redis.io/redis-stable.tar.gz
2. To compile Redis, enter the following lines in your terminal in sequence:

    `wget http://download.redis.io/redis-stable.tar.gz`
    
    `tar xvzf redis-stable.tar.gz`

    `cd redis-stable`

    `make`

3. (Optional but highly recommended) Test whether the build works properly with: `make test`. If it works properly, you should see "All tests passed without errors!".

4. (Optional but highly recommended) To copy the command line and interface into the proper places for use, type the command: `sudo make install`. This is synonymous to typing:

    `sudo cp src/redis-server /usr/local/bin/`

    `sudo cp src/redis-cli /usr/local/bin/`

## Starting

5. Type `redis-server` into the command line to start the Redis server (this is simply executing the redis-server binary) **Note this 

