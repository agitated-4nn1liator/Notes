- Stands for Data Flow Diagram.
- It is a visual representation of flow of data within the system.
- It is capable of illustrating the incoming data, outgoing data and data store.
- DFD can be represented in several different ways. It belongs to structured-analysis 1 tools.

![[basic_dfd.png | 400]]
# Characteristics Of DFD
1. **Graphical Representation:** DFD use symbols to represent the flow of data, simplifying the complex system into understandable visual elements.
2. **Problem Analysis:** DFDs are very useful in understanding the system and can be used effectively during analysis.
3. **Abstraction:** It abstracts the implementation details and focusses on data flow and processes.
4. **Hierarchy:** Data Flow Diagram (DFD) provides a hierarchy of a system. High- level diagram i.e. 0-level diagram provides an overview of entire system while lower-level diagram like 1-level DFD and beyond provides a detailed data flow of individual process.
# Levels Of DFD
DFDs are categorized into different levels, each level providing different degrees of details. The levels are numbered from 0 and up. The higher the number, the more detailed the diagram becomes.
## Level 0 DFD
- It is the highest level diagram showing the least details.
- It represents the system as a single process, with its interaction with external entities.
- It shows major processes, data flows, and data stores in the system.
- It doesn't provide any internal workings of these processes.
- It is also known as a context diagram as it abstracts the system's operations and shows how data enters and leaves the system.
## Level 1 DFD
- It provides a more detailed view of the system.
- It breaks down the major processes identified in the level 0 DFD into sub-processes.
- Each sub-process is depicted as a separate process in level 1 DFD.
- The data flows and data stores related to each sub-process are also shown.
## Level 2 DFD
- It further breaks down the sub-processes from level 1 DFD into additional sub-processes.
- It provides an even more detailed view.
- It is useful when dealing with specific requirements or parts of the system that need closer examination of their processes and interactions.
## Level 3 DFD
- It is the most detailed level of DFD.
- It provides a detailed view of the processes, data flow and data stores in the system.
- It is used for complex systems where a high level of detail is required to understand the system.
- It includes detailed descriptions of each process, data flow and data store.
# Types of DFD
DFDs can be classified into 2 main types: Logical DFD and Physical DFD.
## Logical DFD
- It mainly focuses on the system process and illustrates how data flows in the system.
- It focuses on high level processes and data flow without diving deep into technical implementation details.
- It is used to describe how data is moved from one entity to another.
![[logical_dfd.png]]
## Physical DFD
- It shows how data flow is actually implemented in the system.
- In physical DFD, additional details are included such as data storage, data transmission, and specific technology or system components.
- They are more detailed and provide a closer look at the actual implementation of the system.
![[physical_dfd.png]]
# Components Of DFD
A DFD consists of 4 main components:
1. **Process:** Input to output transformation in a system takes place because of process function. The symbols of a process are rectangular with rounded corners, oval, rectangle or a circle.
2. **Data flow:** Data flow describes the information transferring between different parts of the systems. The arrow symbol is the symbol of data flow.
3. **Warehouse (Data store):** The data is stored in the warehouse for later use. Two horizontal lines represent the symbol of the store.
4. **Terminator (External Entity):** The Terminator is an external entity that stands outside of the system and communicates with the system. It can be, for example, organizations like banks, groups of people like customers or different departments of the same organization, which is not a part of the model system and is an external entity. Modeled systems also communicate with terminator.

![[components_dfd.png | 500]]
## Rules For DFD
**Data can flow from:**
- Terminator or External Entity → Process
- Process → Terminator or External Entity
- Process → Data Store
- Data Store → Process
- Process → Process

**Data can not flow from:**
- Terminator or External Entity → Terminator or External Entity
- Terminator or External Entity → Data Store
- Data Store → Terminator or External Entity
- Data Store → Data Store

