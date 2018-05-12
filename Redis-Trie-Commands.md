Here are the Redis Commands the Redis Trie team will be providing support for.

### TNEW 
TNEW creates a new trie with the specified key name. Returns 1 on success and 0 on error.        

       redis> TNEW key1
       (integer) 1

### TFREE
TFREE deletes a trie with the specified key name. Returns 1 on success and 0 on error.

       redis> TFREE key1
       (integer) 1
       redis> TFREE key1
       (integer) 0    

### TADDNODE
TADDNODE adds a string to an existing trie. 

       TADDNODE key value

### TINSSTR
       TINSSTR key key

### TDELSTR
       TDELSTR key key

### TSEARCH
       TSEARCH key key