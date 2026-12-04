**see slides plz**
# Message Passing
Pair of primitives: send (destination, message), receive (source, message)
Message Format: Headers and Body
	headers: type, IDs, length, priority, seq #
Communication requires *synchronization*, Sender must send before receiver can receive
1.Blocking send, Blocking receive
- Known as a rendezvous
- Both sender and receiver are blocked until message is delivered
- (*+*) Allows for tight synchronization between processes.
2.Non-Blocking send, Blocking receive
- Sender continues on
- (*+*) Most useful combination
- (*-*) Programmer is responsible to determine that a message has been received
3.Non-Blocking send, Non-Blocking receive
- (*+*) Avoid blocking the receiving process if the sending process fails
- (*-*) if a message is sent after a process has already executed a matching receive, the message will be lost

*Addressing:*
1.Direct addressing
- Send primitive includes a specific identifier of the dest process in headers
- Receive primitive could either:
	- Explicit address: also explicit in headers
	- Implicit address: use source param to return a value when the receive operation has been performed (e.g. case of printer-server process)
2.Indirect Addressing
- Msg’s are sent to a shared data structure consisting of queues, called mailboxes
- One process sends a msg to the mailbox and the other process picks up the msg from the mailbox
	- one-to-one mailbox
	- many-to-one mailbox (port)
	- one-to-many mailbox
	- many-to-many mailbox
- Mailbox Ownership: By created process (e.g. port) or By OS
**Message Passing as Mutual Exclusion**
![[Pasted image 20261130002615.png]]
it acts as a mutual exclusion because when u receive u block yourself
and how many processes are going to be blocked? by how many null messages u sent!

![[Pasted image 20261130003305.png]]
`mayproduce` is to make it on-demand, the producer will produce only to the number of customers(the for loop), if none the producer would be blocked
- it's default protected by mailbox in critical section
- all blocked receive and non-blocked send
# Ex) Barber shop
**Description**
3 chairs, 3 barbers, waiting area: 4 customers on a sofa. Others in standing area
1 cash register, No dedicated cashier, One of barbers accept payment
Only 20 customers inside the shop, Total of 50 customers

Customer not enter shop if it is filled (should *wait* outside the shop).
Once inside, he takes a seat on *sofa* or *stands* if it is filled.
When a barber is free:
- customer that has been on the sofa the longest is served
- the standing one (if any) that has been in the shop the longest takes a seat on the sofa.
When a customer’s haircut is finished, *any* barber can accept payment,
payment is accepted for *one customer at a time*.
The barbers divide their time among:
1. cutting hair
2. Accepting payment,
3. sleeping in their chair waiting for a customer.

**Solution Steps:**
1. Understand the problem very well (slight change è totally different solution)
2. Determine the functions and number of threads for each
	Any entity that makes actions should be a function
	Functions: Customer, Barber, Cashier(cuz of word *any* it became a separate function)
	Threads in order: 50, 3(min between no barbers and chairs), 1
3. Write down the sequence of actions considering the use of semaphores for:
	1. Protecting shared resources (Mutual exclusion)
	2. Critical sections with > 1
	3. Dependencies/Synchronization
*Critical Section VS Dependencies*: first one is inside the same function but the second between different functions

**U should open slides here i ain't gonna copy paste slides nigga**
**open ANN2**
