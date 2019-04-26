### Hash Tables
Hash tables use hash functions to put data into unique buckets that are readable in constant time. They make it easy and fast to find things.

One way to think about them is with a butler. Let's say I have a bunch of slightly different shirts, but I don't want to have to rifle through my whole closet to find exactly the one I want. I could just... hire a butler. The butler will have a system. Since his whole job is to find shirts, he'll make sure his system allows him to find exactly the right shirt at any given time, on command, instantly.

The butler is the hash function. I give him a shirt, he handles storing it in the right place and retrieving it when necessary. For the sake of the example, we'll say he's storing my shirts in buckets. He's eccentric.

But what happens when I give him two shirts that both go in the same bucket, according to his system? A collision! Either I'd have to find a new butler with a better system, or my butler could use a system of linked buckets on a string  (a linked list) to store shirts in. He'll have one shirt in each bucket and iterate through the linked buckets to find a shirt.

If I still get too many collisions, my butler will have a bunch of similar shirts in buckets on strings to search through, and then he's iterating through `n` shirts just like I'd have to without a system. In that case, I'll have to fire him and get a different butler/hash function.