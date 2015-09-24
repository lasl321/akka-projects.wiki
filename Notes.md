# Notes

* Concurrency and parallelism are _not_ the same thing
* Actors are asynchronous by nature
* Non-blocking means that no thread is able to indefinitely delay others
* Starvation means some tasks can continue to make progress
* Livelock means that participants switch states. Like _bouncing_
* Race condition is related to the ordering of a set of events
* Recommended books
 * The Art of Multiprocessor Programming, M. Herlihy and N Shavit, 2008. ISBN 978-0123705914
 * Java Concurrency in Practice, B. Goetz, T. Peierls, J. Bloch, J. Bowbeer, D. Holmes and D. Lea, 2006. ISBN 978-0321349606
* Actor system is described as a way to "arrange their (Actors') functions into an organizational structure and think about how to escalate failure"
* Each actor has a single supervisor, the actor that created it
* Actors send failure messages to their supervisors, asking for help
* The main problem with actors is deciding who should supervise what
* Actors also have importance, and that may determine who does what work
 * Potentially dangerous operations might be best handled by child tasks
* There is a difference between _supervising_ and _watching_ a child task
* Actor _systems_ can also be used as the building blocks in functional hierarchies

