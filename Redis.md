# Setting Up
## Installation
1. First download Redis either from the [redis.io](https://redis.io/) website or from this special link that always directs you to the latest version of Redis: http://download.redis.io/redis-stable.tar.gz
2. To compile Redis, enter the following lines in your terminal in sequence:

    `wget http://download.redis.io/redis-stable.tar.gz`
    
    `tar xvzf redis-stable.tar.gz`

    `cd redis-stable`

    `make`

***

*** Note about the src directory ***
    
The src directory contains multiple executables. Here is a brief overview of each one:
    
* **redis-server** is the Redis Server itself
    
* **redis-sentinel** is the Redis Sentinel executable (monitoring and failover)
    
* **redis-cli** is the command line interface utility to talk with Redis
    
* **redis-benchmark** is used to check Redis performances

* **redis-check-aof** and **redis-check-dump** are useful in the rare event of corrupted data files

***


3. (Optional but highly recommended) Test whether the build works properly with: `make test`. If it works properly, you should see "All tests passed without errors!".

4. (Optional but highly recommended) To copy the command line and interface into the proper places for use, type the command: `sudo make install`. This is synonymous to typing:

    `sudo cp src/redis-server /usr/local/bin/`

    `sudo cp src/redis-cli /usr/local/bin/`

## Starting

5. From here on out, it'll be assumed that /usr/local/bin is in your PATH environment. Type `redis-server` into the command line to start the Redis server (this is simply executing the redis-server binary) **Note this starts Redis without any configuration file. This is sufficient when first starting out or when you're intending to play around with it. In order to start Redis with a configuration file, simply type in the full file path after redis-server as an argument. I.e. if your Redis file is called "redis.conf" and it's in the etc/ directory, you would type `redis-server /etc/redis.conf`

## Check if Redis is Working

6. To first check if Redis is working, type `redis-cli ping` (WHILE the Redis server is running). You should get a response of "PONG". This sends a command and its arguments to the instance of the Redis server currently running. You can also simply type in `redis-cli` to start an interactive mode. 

**[Source](https://redis.io/topics/quickstart)**
# Data Structures

Redis is a data structures server so unlike in plain-key value stores in which string keys are associated with string values, string keys can be associated with other types of values (more complex data structures). Some of the data structures Redis provides support for are:

* Binary-safe strings
* Lists- essentially linked lists that are sorted according to order of assertion
* Sets- unique unsorted elements
* Sorted Sets- sets in which every string element is assorted to a floating point value. Gives the possibility of retrieving a certain subset of elements (i.e. top 10)
* Hashes- just like an normal hash in which string hashes are associated with string values
* Bit arrays (bitmaps)- allows for the possibility of handling string values like an array of bits and manipulating bits
* HyperLogLogs- probabilistic data structure which is used in order to estimate the cardinality of a set

*** Commands will be denoted in all caps

## Keys
* You can use any binary sequence for a key
* Maximum allowed key size is 512 MB
* Be consistent with keys
* Find a balance in length for keys

## Strings
* **SET** assigns a value to a string key. Reassigns if key already has a value. Read more about options for SET [here](https://redis.io/commands/set).

       set [key name] [value]

* **GET** retrieves the value of a string key. Read more about options for GET [here](https://redis.io/commands/get).

       get [key name]

* **INCR** parses a string value into an integer, increments it by 1, and reassigns it to the original key. Read more about options for INCR [here](https://redis.io/commands/incr). Additionally, this is atomic, meaning if two people on the same server perform this operation on the same existing key, it will increment by 2. Similar commands to INCR include [INCRBY](https://redis.io/commands/incrby), [DECR](https://redis.io/commands/decr) and [DECRBY](https://redis.io/commands/decrby).

       incr [key name]

* **GETSET** sets a key to a new value and returns the old value. Read more about options for GETSET [here](https://redis.io/commands/getset).

       getset [key name] [value]

* **MSET** and **MGET** respectively set multiple keys to values at a time and get the values of multiple keys at a time. Read more about MSET [here](https://redis.io/commands/mset) and about MGET [here](https://redis.io/commands/mget).

       mset [key1] [key2] [key3] [value1] [value2] [value3]
       mget [key1] [key2] [key3]

* **EXISTS** returns a 1 if a key exists and 0 if not. Read more about EXISTS [here](https://redis.io/commands/exists).

       exists [key name]

* **DEL** returns a 1 if a key has been successfully deleted and 0 if not. Read more about DEL [here](https://redis.io/commands/del).

       del [key name]

* **TYPE** returns the type of a key. Read more about TYPE [here](https://redis.io/commands/type).

       type [key name]



 
    

**[Source](https://redis.io/topics/data-types-intro)** 