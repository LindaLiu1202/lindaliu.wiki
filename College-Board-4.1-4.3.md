## 4.1 The Internet:
* A computing device is a physical artifact that can run a program.
  * E.g. computers, tablets, servers, routers, and smart sensors
* A **computing system** is a group of computing devices and programs working together for a common purpose
* A **computing network** is a group of interconnected computing devices capable of sending or receiving data
  * A **packet **is a small amount of data sent over a network. Each packet also includes the source and the destination information.
* A **computer network** is a type of computing system
  * **Packet Switching**: The message (file) is broken up into packets and sent in any order. The packets are reassembled by the recipient’s device.
* A **path **between two computing devices on a computer network (a sender and a receiver) is a sequence of directly connected computing devices that begins at the sender and ends at the receiver
* **Routing **is the process of finding a path from sender to receiver
* The **bandwidth **of a computer network is the maximum amount of data that can be sent in a fixed amount of timeBandwidth is usually measured in bits per second
* Why do computers need to connect?
  * Make things more efficient, we connect to go ahead and transmit data to make things a little be easier
* Why do we use packets to transmit data?
  * Because we can’t take it and move it through the internet all at once.
* The **internet **is a computer network consisting of interconnected networks that use standardized, open (nonproprietary) communication protocols.
* Access to the internet depends on the ability to connect a computing device to an internet connected device.
* A **protocol **is an agreed-upon set of rules that specify the behavior of a system
* The protocols used in the Internet are open, which allows users to easily connect additional computing devices to the Internet.
  * a primary reason for the use of open protocols on the Internet?
    * Open protocols provide a way to standardize data transmission between different devices.
* Routing on the Internet is usually dynamic; it is not specified in advance.
* The scalability of a system is the capacity for the system to change in size and scala to meet demands.
  * The Internet was designed to be scalable.
* Information is passed through the Internet as a d**ata stream**. 
  * **Data streams** contain chunks of data, which are encapsulated in packets.
* Packets contain a chunk of data and metadata used for routing the papacket between the origin and the destination on the internet as well as for data reassembly.
* Plackets may arrive at the destination in order, out of order, or not at all.
* IP, TCP, and UDP are common protocols used on the Internet.
* The **World Wide Web** is a system of linked pages, programs, and files.
  * HTTP is a protocol used by the World Wide Web.
  * The World Wide Web uses the Internet. But it is not the internet.
  * The relationship between the World Wide Web and the Internet?
    * The World Wide Web is a system of linked pages, programs, and files that is accessed using a network called the Internet.

## 4.2 Fault Toleration:
* Benefits of fault toleration
  * The more complex network is redundant and uses more resources and wires. But it is fault-tolerant since if one or more of the paths goes down, all devices can still communicate. So it’s very important to have redundancy in your network.
* Identify vulnerabilities to failure in a system
  * In a simple network, although it uses less resources, it’s not fault-tolerant since if one or more of the paths goes down, some devices may be cut off and cannot communicate to the rest of the devices.
* The Internet has been engineered to be fault-tolerant, with abstractions for routing and transmitting data.
* **Redundancy **is the inclusion of extra components that can be used to mitigate failure of a system if other components fail.
* One way to accomplish network redundancy is by having more than one path between any connected devices.
  * If a particular device or connection on the Internet fails, subsequent data will be sent via a different route, if possible.
* When a system can support failures and still continue to function, it is called fault-tolerant. This is important because elements of complex systems fail at unexpected times, often in groups, and fault tolerance allows users to continue to use the network.
* Redundancy within a system often requires additional resources but can provide the benefit of fault tolerance.
* The redundancy of routing options between two points increases the reliability of the Internet and helps it scale to more devices and more people.
* More devices with more network connections only makes the network stronger.

## 4.3 Parallel and Distributed Computing:
* The benefits and challenges of parallel and distributed computing
* Computer Tasks
  * A computer needs to handle many tasks as it operates:
    * **System tasks**: the operating system has dozens of tasks, like scheduling what it will be doing next, managing hardware, working with the network, etc.
    * **User Tasks**: executing programs that the user has selected , such as running Ms Excel And MS Word, or computer games
  * Tasks need to be **scheduled **by the operating system. Balance tasks so all CPUs are being used evenly and fully.
* Running tasks can be done sequentially, in parallel, and be distributed to other computers.
* **Sequential computing** is a computational model in which operations are performed in order one at a time (tasks are done one after another).
  * A sequential solution takes a sling as the sum of all of its steps
  * Why would it do that?
    * Limited hardware: only has one CPU (older hardware)
    * Tasks are dependent: Task B depends on Task A, and Task C depends on Task B. So the needed order is A, B, and finally C.
  * Execution Time: add up all the individual task execution times
* **Parallel computing** is a computational model where the program is broken into multiple smaller sequential computing operations, some of which are performed simultaneously.
  * Normally done on the same computer
  * Consists of a parallel portion and a sequential portion
  * Solutions that use parallel computing can scale more effectively than solutions that use sequential computing
  * Execution Time: Time equals the longest time taken on any given processor
    * A parallel computing solution takes a sling as its sequential tasks plus the longest of its parallel tasks
    * Parallel processing works best when the tasks are independent from each other - they don’t depend on each other’s answers
* Comparing efficiency of solutions can be done by comparing the time it takes them to perform the same task
* The “speedup” of a parallel solution is measured in the time it took to complete the task sequentially divided by the time time it took to complete the task when done in parallel
  * Solutions that use parallel computing can scale more effectively than solutions that use sequential computing
  * Note: When increasing the use of parallel computing in a solution, the efficiency of the solution is still limited by the sequential portion. This means that at some point, adding parallel portions will no longer significantly increase efficiency.
* **Distributed computing** is a computational model in which multiple devices are used to run a program/the sending of tasks from one computer to one more of others.
  * Can mix sequential and parallel computing, based on how it send out tasks to other computers to work
  * Distributed computing allows problems to be solved that could not be solved on single computer because of either the processing time of the storage needs involved
  * Distributed computing allows much larger problems to be solved quicker than it could be solved using a single computer

* How is parallel different from sequential execution of task:
  * Uses more than one physical computer
  * The computers, data, and tasks can be very different from each other
  * Needs a network
  * Is a mix of sequential and parallel execution of tasks
  * Can take longer based on the network and waiting for responses from other computers

