Concurrency arises in: Multiple applications - Structured applications - Operating system structure
- **atomic operation**
	Operation that always runs to completion or not at all (it is indivisible), On most machines, loads & stores of words are atomic by h/w design
- **critical section** 
	A section of code within a process that requires access to shared resources and that must not be executed while another process is in a corresponding section of code.
- **deadlock**
	A situation in which two or more processes are unable to proceed because each is waiting for one of the others to do something.
- **livelock**
	A situation in which two or more processes continuously change their states in response to changes in the other process(es) without doing any useful work.
- **mutual exclusion**
	The requirement that when one process is in a critical section that accesses shared resources, no other process may be in a critical section that accesses any of those shared resources.
- **race condition**
	A situation in which multiple threads or processes read and write a shared data item and the final result depends on the relative timing of their execution.
- **starvation**
	A situation in which a runnable process is overlooked indefinitely by the scheduler; although it is able to proceed, it is never chosen.
![[Pasted image 20261125124811.png]]
**Ex1 (H/W): unaware of each other (Competition)**: A Printer -> Each should be printed as a whole
**Ex2 (S/W): unaware of each other (Competition)**: Code(input and output) -> Execute it sequential not parallel
**Ex3: indirect aware (Cooperation: share)**: Code (counter) -> Data Coherence
>Solution: Protect any shared resource by Critical Section(Mutual Exclusion)

**Requirements for Mutual Exclusion:**
- Only one process at a time is allowed in the critical section for a resource
- A process that halts in its noncritical section must do so without interfering with others
- No deadlock or starvation
- If no process in critical section, a process must not be delayed access
- *No assumptions* are made about relative process speeds or number of processes
- A process remains inside its critical section for a finite time only
# SOL1: H/W Support
**OPT#1: Locks using interrupts**
![[Pasted image 20261125132654.png]]
*Negatives*:
- Lock the entire building!! (Inefficient use of resources)
- Can’t give lock implementation to users
- Doesn’t work well on multiprocessor
*Alternative*: atomic instruction sequences
- These instructions read a value and write a new value atomically
- Hardware is responsible for implementing this correctly
- Unlike disabling interrupts, can be used on both uniprocessors and multiprocessors
**OPT#2: Locks using exchange**
![[Pasted image 20261125143236.png]]
the queue is to sleep the process to solve the busy waiting issue
we will use spinlock on sleeplock because the queue itself is shared 
*What about release guard when going to sleep?*
Before Putting thread on the wait queue?
- Release can check the queue and not wake up thread è missing wake-up
After putting the thread on the wait queue
- Release puts the thread on the ready queue, but the thread still thinks it needs to go to sleep
- Miss wakeup and still holds lock (deadlock!)
Want to put it after sleep(). But – how?
- In Sleep: Protect the process queue(s) then release the guard. This ensures no missing wake-up even if release is called.
*Positives(SpinLock)* Usually used for short-time critical section
	1.Machine can receive interrupts
	2.User code can use this lock
	3.Works on a multiprocessor
	4.No System Calls at all
*Negatives(SpinLock)*
	1.busy-waiting
	2.Starvation is possible
	3.Cache coherence issue in multi-cores
	4.Priority Inversion: If busy-waiting thread has higher priority than thread holding lock -> no progress!
*Positives(SleepLock)* Usually used for long-time critical section
	1.Machine can receive interrupts
	2.User code can use this lock
	3.Works on a multiprocessor
	4.Solve Busy-Waiting
*Negatives(SleepLock)*
	1.Priority Inversion: If busy-waiting thread on “guard” has higher priority than thread holding lock -> no progress!
	2.Need system call when we sleep() and wakeup() (x25 more than function call)
# SOL2: OS/Lang. Support
**Semaphore**
- An integer value used for signaling among processes.
- Only three operations:
	1.initialize
	2.decrement (semWait)
	3.increment (semSignal)
- Can’t read or write value, except to set it initially
- All are atomic, not subject to interruption
![[Pasted image 20261125151432.png]]
*see slides for examples*
steps:
- s = 2, semWait -> 1 -> semWait ->0 -> semWait -> -1
- semSignal -> 0 -> take from the queue
- when it's positive u can take any process not just from the queue

+ve value indicates what? processes that can enter CS
-ve value indicates what? processes that are blocked on the semaphore
How to ensure atomic of wait & signal? Use SpinLocks, cuz it short-time
![[Pasted image 20261125152236.png]]
Pros:
- No busy-waiting
- Applicable to any number of processes
- Applicable on Uni or Multi processors
- Support multiple critical sections
- No starvation
	- selection of a waiting process is FIFO
- No deadlock in Priority Inversion
Cons:
- Semaphores are dual purpose:
	1.Critical section
	2.Synchronization
- Slight change in order of wait’s can lead to deadlock!! (see next example…stay tuned)