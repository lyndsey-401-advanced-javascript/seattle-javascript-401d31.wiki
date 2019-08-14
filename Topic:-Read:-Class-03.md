Read
fs module docs
understanding error first callbacks
eloquent javascript - Async (Chapter 11)
ydkjs - Async
ydkjs - Callbacks
ydkjs - Promises
mdn - async/await
understanding jest mocks

We are stepping into asynchronous programming and threading. In a synchronous program model, your processes can only happen one at a time. Every function you call has to run completely -and finish- before it can move onto the next task. This is inefficient. What if there are other things that your computer's processor could be doing in the meantime? Or other functions it could initiate while one function runs? 

Enter asynchronous programming. It allows for multiple 'things' to happen in your code at once, by letting a function run in the background and rapidly switching between threads of other functions while it waits for previous processes to complete. When that action is completed, the result is sent back and can be accessed by the callback in the function requesting the data in the first place. 



Key Terms:

THREAD: another running process whose execution may be interwoven with other programs by the operating system—(since most modern computers contain multiple processors, multiple threads may even run at the same time, on different processors)

CALLBACK: a function passed into another function as an argument, which is then invoked inside the outer function to complete the given process

