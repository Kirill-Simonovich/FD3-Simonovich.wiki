1. **Algorithmic Complexity of Finding an Element in a Binary Tree:**
   - *Additional Question 1:* The complexity of finding an element in a binary tree is O(log n) for balanced trees, while for a sorted array, it is O(log n) for binary search. However, in the worst case, an unbalanced binary tree can have a complexity of O(n). 
   - *Additional Question 2:* Yes, the algorithmic complexity can change based on whether the binary tree is balanced or unbalanced. A balanced tree ensures logarithmic time complexity, while an unbalanced tree may lead to linear time complexity.

2. **Difference Between a Process and a Thread:**
   - *Additional Question 1:* Processes have separate memory spaces, while threads share the same memory space within a process. Processes communicate via inter-process communication (IPC), and threads communicate through shared data. Resources like files and memory are generally shared among threads in a process.
   - *Additional Question 2:* Multiple threads are preferred when tasks need to share data and communication is more efficient. Multiple processes are chosen for better isolation and stability since a crash in one process doesn't affect others.

3. **Ways to Create a New Thread in Java:**
   - *Additional Question 1:* Extending the Thread class involves creating a new class that extends Thread, while implementing the Runnable interface requires implementing the run() method in a class. Implementing Runnable is often preferred for better flexibility and avoiding the limitations of single inheritance.
   - *Additional Question 2:* Execution priority can be controlled using the setPriority() method in the Thread class. Thread priorities range from Thread.MIN_PRIORITY to Thread.MAX_PRIORITY, and the default priority is Thread.NORM_PRIORITY.

4. **Pros and Cons of Having an INDEX in a Relational Database:**
   - *Additional Question 1:* Indexing improves read performance by enabling faster data retrieval, but it may slow down write operations due to the overhead of maintaining indexes during inserts, updates, and deletes.
   - *Additional Question 2:* Indexes may become a drawback in situations with frequent write operations or when the dataset is small, leading to additional storage overhead without significant performance gains.

5. **PATCH Method in HTTP Requests:**
   - *Additional Question 1:* The PATCH method is chosen when you want to apply a partial update to a resource, modifying only the specified fields. It is useful when updating the entire resource is unnecessary or inefficient.
   - *Additional Question 2:* The PATCH method supports partial updates by allowing clients to send only the changes that need to be applied, reducing the amount of data transmitted and improving efficiency in RESTful APIs.

6. **Security of JWT Token:**
   - *Additional Question 1:* Digital signatures ensure the integrity and authenticity of JWT tokens by providing a way to verify that the token has not been tampered with and was issued by a trusted party.
   - *Additional Question 2:* JWT handles token expiration by including an expiration time (exp) claim in the token payload. Clients and servers should check this claim to ensure the token is still valid.

7. **API Gateway:**
   - *Additional Question 1:* An API gateway contributes to microservices architecture by acting as a centralized entry point for managing and routing requests to various microservices. It enhances scalability by handling tasks like load balancing and caching.
   - *Additional Question 2:* Common features provided by API gateways include request routing, load balancing, authentication, authorization, rate limiting, and logging for monitoring and security purposes.

8. **Finding and Killing a Process in Linux:**
   - *Additional Question 1:* The `kill` command sends signals to processes, with the default signal being SIGTERM (terminate). Different signals, such as SIGKILL (force termination) and SIGINT (interrupt), can be specified.
   - *Additional Question 2:* `kill -9` sends the SIGKILL signal, forcefully terminating the process. It doesn't allow the process to perform any cleanup or save state, and it's often used as a last resort when a process is unresponsive to regular termination signals.

9. **Making Docker Container Accessible from Outside the Internal Network:**
   - *Additional Question 1:* Publishing ports in Docker allows external access to specific ports on the host machine, mapping them to ports inside the container. It enables communication with services running inside the container.
   - *Additional Question 2:* To secure a Docker container externally, you can use firewalls, bind container ports to specific host interfaces, and implement secure communication protocols like HTTPS.

10. **Difference Between SPY and MOCK in Testing:**
    - *Additional Question 1:* A spy allows real methods to be called, while a mock replaces the actual methods with custom behavior. Spies are more like wrappers around real objects, whereas mocks are used to set expectations and define specific behaviors.
    - *Additional Question 2:* Spies and mocks contribute to isolation in unit testing by allowing the testing of individual units without dependencies on external systems, ensuring that tests focus solely on the unit being tested.