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
* Actors can switch behavior by using the Become method
* Actors can stash messages for later processing. If put in mailboxes, they are saved in case of a restart.
* To complete a Task with an exception you need to send a Failure message to the sender. This is not done automatically when an actor throws an exception while processing a message.
* If for a message, there is no sender, then the sender defaults to a 'dead letter' actor ref.
* You can also send an actor a poison pill message which will stop the actor when the message is processed.
* There is a gracefull stop.
* You can kill an actor by sending a Kill message. This will cause the actor to throw a ActorKilledException triggering a failure. The actor sill suspend operation and its supervisor will be asked how to handle the failure.
* When an exception happens, the message is lost. It is not re-tried.
 * Nothing happens to the mailbox
 * The actor is suspended and the supervision process is started.
* Initialization 
 * Constructor
  * Invoked for every incarnation of the actor
  * But there are cases when one would like to avoid reinitializing internals on restart.
 * PreStart
  * Can be used to run behavior once (by overriding the PostRestart method)
 * Via message passing
  * Use Become and finite state-machine for actor initialization
  * Can also use Stash functionality to make sure no messages are lost
  * Should use other patterns first
* What are Props? A configuration class to specify options for the creation of actors
 * Patterns for creation seem to resemble factories
* Hierarchy of actors should be created to fit the logical failure-handling struture of the application
* Name parameters are optional but you should preferably name your actors
 * Name is used in log messages
* Actor type dependencies can only be of a transient nature
* When injecting dependecies into actor, using singleton or transient scope is fine
* A router is a special type of actor whose job is to route messages to other actors called routees
* By default, pool routers use a custom strategy that only returns Escalate for all exceptions, the router supervising the failing worker will then escalate to it's own parent, if the parent of the router decides to restart the router, all the pool workers will also be recreated as a result.
* There are also group routers which do not create their own children
* There is a consistent hashing algorithm for routing
* *What really is ActorSelection?*
 
