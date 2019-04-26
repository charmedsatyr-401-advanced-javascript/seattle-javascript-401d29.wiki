### The Tailor's Insertion Sort

Inserting items in order one by one from a group of unsorted items at the end of a structure into the right spot in a sorted beginning subset *does* seem inefficient. However, I enjoyed the tailor's tale because it gave an example of a use case for this inefficient sort.

Nonetheless, the insertion sort is still only good for a small quantity of items, even in the tailor's case.

The expense of inserting one item is small when the tailor just has to slide a handful of jackets down a short rack. However, if the tailor got really busy and had a row of coats 100 feet long, the insertion sort would become cumbersome. First of all, he would have to walk back and forth carrying coats from the end into spaces in the middle, and walking long distances repeatedly would be inefficient. It would also require a great deal of strength to slide a long row of coats down, due to the friction of so many hangers against the clothing rack. It's easy to slide one coat, but 100 feet worth of coats might be too much to do repeatedly.

In this case, it might be better for the tailor to choose a different sorting method. He might choose one with a cart--a helper data structure--to use while inserting coats, to help him keep his coats ordered by size, or he might start using a mechanical rack that could always return a coat with a particular id to him quickly. Would that be the equivalent of a hash table?