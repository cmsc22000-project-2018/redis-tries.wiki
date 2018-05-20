Here are the Redis Commands the Redis Trie team will be providing support for (more will be added as we extend our implementation):

### TRIE.INSERT key value
TRIE.INSERT inserts a string into a given trie key. If the key does not previously exist, a new trie will be created and the string will be inserted into this new trie; otherwise the string will be inserted into the existing trie. Prints "Success" on success and returns 0 on error.        

       redis> TRIE.INSERT key1 helloworld
       "Success"

### TRIE.CONTAINS key value
TRIE.CONTAINS checks if a string exists in a given trie key. If the key does not previously exist, an error will be thrown. Otherwise, different messages will be printed based on whether the string is contained within the trie. If the string is contained within the trie, the following will be printed: "The trie contains s" where s is the word. If the string is not contained within the trie, the following will be printed: "The trie does not contain s" where s is the word. If the string is contained within the trie as a prefix but not as a word, the following will be printed: "The trie contains the prefix s, but not the word" where s is the word.

       redis> T.INSERT key1 helloworld
       "Success"
       redis> T.CONTAINS key1 helloworld
       "The trie contains helloworld"
       redis> T.CONTAINS key1 goodbye
       "The trie does not contain goodbye"
       redis> T.CONTAINS key1 hello
       "The trie contains the prefix hello, but not the word"
