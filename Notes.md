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
* Actors should be as efficient as possible
* Objects passed around should be immutable
 * Mutability puts you back in .NET concurrency land
* For calls that _have to_ block, the recommended option is to create a dedicated thread pool. The creation of the pool can be delegated to Akka.
* Actors use references to hide internal state
* Having inconsistent state is _fatal_
* Actor behavior can change over time 
* An actor's initial behavior is important
* An actor must always handle the next dequeued message, otherwise it's considered a failure
* The _supervisor strategy_ determines how the actor handles faults from its children
 * There is only one strategy per actor. If there is a need for multiple different strategies per children, the children should be grouped beneath intermediate supervisors with matching strategies.
* There is a concept of a _dead letter_
 * Messages from actors that fail are sent to a dead letter mailbox
 * Can use the dead letter mailbox to figure out why failures are taking place
* Actors change their internal state based on the content of messages
* Message passing is not a new idea
 * But the idea of passing messages asynchronously is
* Since everything is a message, actors can keep a history of their function calls
* There are actors created by default
 * User, system and root guardians
* Bubble-walker is the name of the root guardian
 * Since it is not a real actor
* Lifecycle monitoring is called Death Watch in Akka
* Each actor may monitor any other actor
 * Can only react to actor's termination
* Remember the difference between ActorOf and ActorSelection
* Note that there are both logical paths and physical paths
* There are top level scopes for actor paths
* deadLetter is a dead letter actor, which is where all messages send to stopped or non-existing actors are re-routed.
 
