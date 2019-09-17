JavaScript is synchronous by default. This means that it is like a long connected piece of thread and each function is a bead that has to clear to move on to the next bead.  Async functions allow you to add a thread that splits off and allows functions on the main like to continue firing.  The split off thread is then merges back into the main function when it is done. Because the thread is split the side function doesn't impede the rest of the applications functions.

If there is something that depends on information from an async function it needs to have instructions that inform it to wait on the async information. Example of this include .then indented under the function or labeling the async function with async on top and await on all dependent functions. 

  