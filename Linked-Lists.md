### Linked Lists
I listened to the BaseCS podcast about linked lists. I recommend listening in for a beginner-friendly introduction: https://www.stitcher.com/podcast/saron-yitbarek/basecs-podcast/e/52315203

A linked list is a kind of linear data structure where work your way through a chain to find what you want. So it might not be super efficient if what you're looking for is at the end of a really long list. But you can reference all sorts of things in each node, and there is flexibility about where whatever you're referencing is actually stored in memory.

### Linked Lists in Your Apartment
The analogy Saron and Vaidehi use is that arrays are like the drawers in your kitchen, and linked lists are like boxes with post-it notes on them, directing you to the next box, stored throughout your house (maybe you just moved in/are on a scavenger hunt). The drawers are like a static data type stored in a specific block of memory. The boxes are like a dynamic data type that can be stored in non-contiguous blocks of memory.

If you want to grab a fork from an array, you go through the kitchen drawers until you find the forks. You can see how many drawers there are, and maybe you know right where the forks are and can just grab one. However, once you run out of space in your kitchen drawers, you need to remodel.

If you want to grab a fork from your boxes, you'll have to start with the first box. Maybe it's in your living room. Does it have forks? Nope? Look at the post-it note (the pointer, in a linked list). It says go to your bathroom and look in the box there. So you go. Forks? No, spoons! The post-it says go out to the garage for the next box. You do this on and on until you find your forks. If you want to add something else to your linked list, you just add a new box with a note at the end, and you can store it anywhere--no remodeling required!