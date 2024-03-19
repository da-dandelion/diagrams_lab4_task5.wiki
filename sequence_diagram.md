
![sequence_diagram drawio (1)](https://github.com/da-dandelion/diagrams_lab4_task5/assets/137822028/c7ad6b62-fc68-493b-aab0-8c1573f55aff)

Sequence diagrams show the order of messages that are passed between elements of a system to complete a particular task or use case. The events that cross system boundaries are used by objects and people (actors) to complete their processes. Also known as system sequence diagrams, they are one of the main types of UML diagrams. They are used to plan the development or extension of a software product and complement UML class diagrams, showing which class data is passed between which elements.

Sequence diagrams extend use-case diagrams - they model the series of events that a scenario or use-case must execute. They are are closer to the actual code as they show all cross-system messages. However, they are still programming language neutral, and thus above the level of actual code.

Read a sequence diagram from the top down. The further you progress down a sequence diagram, the more time has elapsed and the more events have occurred.
Each system/object instance and actor is placed on a lifeline - a vertical dotted line - going across the top of the sequence diagram.

The messages that pass between the lifelines are connectors - solid for an initial message or outgoing call, and dotted for a return value (optional).

When a system has to perform a process that takes some time to complete, use a vertical box on the lifeline (an activation box). The box ‘starts’ when it first receives a message, and ‘ends’ when all messages have been sent/received and the process has been completed.

If an object instance is deleted before the overall sequence ends, its lifeline is terminated in an X.

If a call message creates a new object instance, a new lifeline is added at that point.

Repetition or recursion - where part of a sequence or messages are repeated - is surrounded by a frame shape, also known as a sequence fragment. If this is a complex sub-process, break it out into a separate diagram.