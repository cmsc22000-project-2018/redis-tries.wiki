Here are the Redis Commands the Redis Trie team will be providing support for (more will be added as we extend our implementation):

### TRIE.INSERT key value1 value2 ... valueN
TRIE.INSERT inserts a string into a given trie key. It can insert as many strings as the user types into the commandline. If the key does not previously exist, a new trie will be created and the string will be inserted into this new trie; otherwise the string will be inserted into the existing trie. Returns 0 on success and otherwise, an integer showing how many words were failed to be inserted

       redis> TRIE.INSERT key1 helloworld foo bar
       (int) 0

### TRIE.CONTAINS key value
TRIE.CONTAINS checks if a string exists in a given trie key. If the trie key does not exist, an error will be thrown. Otherwise, different values will be returned based on whether the string is contained within the trie. If the string is contained within the trie, the integer 1 will be returned. If the string is not contained within the trie, the integer 0 will be returned. If the string is contained within the trie as a prefix but not as a word, the integer -1 will be returned.

       redis> TRIE.INSERT key1 helloworld
       (int) 0
       redis> TRIE.CONTAINS key1 helloworld
       (int) 1
       redis> TRIE.CONTAINS key1 goodbye
       (int) 0
       redis> TRIE.CONTAINS key1 hello
       (int) -1
       

### TRIE.COMPLETIONS key value
TRIE.COMPLETIONS returns the number of possible endings a given prefix has in a given trie key. If the key does not previously exist, an error will be thrown. Otherwise, the command will return the number of possible endings the prefix has. In the case of the prefix not being in the trie, the command will return 0.

        redis> TRIE.INSERT key1 ball bash back baffle
        (int) 0
        redis> TRIE.COMPLETIONS key1 ba
        (int) 4
        redis> TRIE.COMPLETIONS key1 foo
        (int) 0
        redis> TRIE.COMPLETIONS key1 ball
        (int) 1
        

### TRIE.APPROXMATCH key prefix (optional)max_edit_distance (optional)num_matches
TRIE.APPROXMATCH returns a list of suggested words that have the given prefix. It requires at least a key, whose value is an existing trie, and a prefix (prefix) to look for within the trie. The first optional argument (max_edit_distance) specifies the edit distance (or how close the words returned can be to the given prefix). If no value is given, the default is 2. The second optional argument (num_matches) specifies the number of "matches", or possible completions, that will be returned by the command. If no value is given, the default is 10 (meaning 10 possible words will be given, if there aren't 10 possible endings the remaining slots will be filled with Redis (nil) values).

       redis> TRIE.INSERT key1 bat back ball bash baffle
       (int) 0
       redis> TRIE.APPROXMATCH key1 ba
        1) bat
        2) back
        3) ball
        4) bash
        5) (nil)
        6) (nil)
        7) (nil)
        8) (nil)
        9) (nil)
        10) (nil)
       redis> TRIE.APPROXMATCH key1 ba 3
        1) bat
        2) back
        3) ball
        4) bash
        5) baffle
        6) (nil)
        7) (nil)
        8) (nil)
        9) (nil)
        10) (nil)
       redis> TRIE.APPROXMATCH key1 ba 2 5
        1) bat
        2) back
        3) ball
        4) bash
        5) baffle