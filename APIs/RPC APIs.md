- Stands for Remote Procedure Call.
- It is a mechanism that allows a program to execute a procedure (subroutine) in a different address space (remotely).
- This different address space is commonly on another computer connected via a shared computer network. 
- The significant aspect of RPC is that the programmer writes the code **as if it were a normal (local) procedure call**, without needing to explicitly write the details for the remote interaction. 
- This means the code for calling a subroutine looks essentially the same whether that subroutine is located locally within the executing program or remotely on another machine.

**In the context of APIs:**
- RPC defines a specific way for applications to interact.
- It represents a particular paradigm or protocol for implementing an API.
- It's a method for one program to request a service from another program located on a remote computer without having to understand the network's underlying details.

**Nature of interaction:**
- RPC is a form of server interaction, where the caller acts as the client and the executor acts as the server.
- It is typically implemented via request-response message passing.
- In the object-oriented programming paradigm, RPCs are represented by **remote method invocation (RMI)**.
- RPC is a form of **inter-process communication (IPC)**, as different processes, whether on the same host or different hosts, operate in distinct virtual or physical address spaces.

**Location transparency (and its limitations):**
- The RPC model implies a level of **location transparency**, meaning that calling procedures are largely the same regardless of whether they are local or remote.
- However, local and remote calls are **usually not identical**, and it's important to distinguish them because remote calls are typically **orders of magnitude slower and less reliable** than local calls.
- Remote calls can **fail due to unpredictable network problems**, and callers often have to deal with these failures without knowing if the remote procedure was actually invoked.
# Message Passing Sequence Of Events
The process of an RPC involves several steps, tracing the request and the reply.
1. The **client calls the client stub**, which is a local procedure call with parameters pushed onto the stack normally.
2. The **client stub packs the parameters into a message** (this packing is called **marshalling**) and then makes a system call to send the message.
3. The **client's local operating system sends the message** from the client machine to the server machine.
4. The **local operating system on the server machine passes the incoming packets to the server stub**.
5. The **server stub unpacks the parameters from the message** (this unpacking is called **unmarshalling**).
6. Finally, the **server stub calls the server procedure**.
7. The **reply then traces the same steps in the reverse direction**.
# REST Vs RPC
- Both RESTful APIs and RPC (Remote Procedure Call) based APIs are models for designing and implementing distributed APIs.
- However, they approach the problem of inter-component communication and system integration differently. 
- The choice between them often depends on the specific problems an organization is trying to solve with its APIs.
## Key Differences
**Core concept and focus**
- **RPC:** A computer program executes a **procedure (subroutine)** in a different address space, often on another computer on a network, as if it were a normal local procedure call.
- **REST:** REST is a description of the design principles underpinning HTTP and the world-wide web. In the HTTP model (which is the only commercially important REST API), the addressable units are **entities (resources)** themselves, and system behaviors are side-effects of creating, updating, or deleting these entities.
****
**Addressing and Endpoints**

- **RPC:** RPC-based APIs often involve exposing procedures (functions) directly. This can lead to endpoint names that include verbs, such as `/api/v1/getAllWorkouts` or `/api/v1/createWorkout`.
- **REST:** RESTful APIs typically **avoid verbs in endpoint names**. Each URL should point towards a **resource** (like a 'box' containing a collection of items). The action to be performed on the resource is indicated by the **HTTP verb** (e.g., GET, POST, PATCH, DELETE). For example, `GET /api/v1/workouts` retrieves all workouts, and `POST /api/v1/workouts` creates a new workout.
****
**Programming model**
- **RPC:** Calling a remote procedure is usually syntactically similar to calling a local procedure, and learning a remote RPC API is much like learning a new programming library.
- **REST:** Learning an API that uses HTTP directly is compared to **learning a database schema**, where you primarily need to understand the entities (like tables) and their properties (like columns).
****
**Efficiency**
- **RPC:** RPC implementations tend to be **efficient**, often encoding data in binary formats, and encouraging relatively small messages. If processing efficiency is a major concern and you control both ends of the communication, RPC (especially `gRPC`) can be an excellent choice.
- **REST:** REST follows an entity-oriented model can decouple the caller from the callee, increasing the chances of meaningful decoupling and making **software easier to change**.
****
**Integration**
- **RPC:** In RPC-based APIs, the identity of an entity is often expressed in a form **local to the application** that houses it. This places the burden on the developer to define an identity valid outside that application for integration purposes.
- **REST:** HTTP-based APIs leverage **URLs for resource identity**, which are immutable, eternal, and globally valid. This simplifies integration applications, as the problem of linking entities across different systems is already solved by using URLs. Logical nesting of URLs, such as `/api/v1/workouts/:workoutId/records`, helps group associated resources together, enhancing clarity.
****
**Error handling**
- **RPC:** While not explicitly detailed in the sources for RPC, it's implied that errors need to be handled.
- **REST:** RESTful APIs emphasise responding with **standard HTTP error codes** for different cases (e.g., 400 for bad request, 500 for internal server error) along with clear error messages. This helps consumers and engineers identify problems more easily.
****
**Data format**
- **RPC:** Data passed in RPC is usually encoded in **binary formats** for efficiency.
- **REST:** APIs should **accept and respond with data in JSON format**. JSON (JavaScript Object Notation) is a standardized, widely supported format, making it suitable for interoperability across different programming languages and frameworks.
