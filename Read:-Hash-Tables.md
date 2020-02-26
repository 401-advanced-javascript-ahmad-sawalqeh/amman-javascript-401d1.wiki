# What is a Hashtable?
Terminology:
1. ***Hash*** - A hash is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose. In the case of a hashtable, it is used to determine the index of the array.
2. ***Buckets*** - A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs.
3. ***Collisions*** - A collision is what happens when more than one key gets hashed to the same location of the hashtable.

## Why do we use them?
1. Hold unique values
1. Dictionary
1. Library

**Creating a Hash**:
```
Key = "Cat"
Value = "Josie"

67 + 97 + 116 = 280

280 * 599 = 69648

69648 % 1024 = 16

Key gets placed in index of 16. 
```

## Internal Methods

* `Add()` - When adding a new key/value pair to a hashtable:
1. * send the key to the GetHash method.
1. * Once you determine the index of where it should be placed, go to that index
1. * Check if something exists at that index already, if it doesn’t, add it with the key/value pair.
1. * If something does exist, add the new key/value pair to the data structure within that bucket.
* `Find()` - The `Find` takes in a key, gets the Hash, and goes to the index location specified. Once at the index location is found in the array, it is then the responsibility of the algorithm the iterate through the bucket and see if the key exists and return the value.
* `Contains()` - The `Contains` method will accept a key, and return a bool on if that key exists inside the hashtable. The best way to do this is to have the contains call the `GetHash` and check the hashtable if the key exists in the table given the index returned.
* `GetHash()` - The `GetHash` will accept a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed.

