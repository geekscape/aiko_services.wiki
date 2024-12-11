- [**All Watched Over by Machines of Loving Grace**](https://web.archive.org/web/20211125232026if_/http://www.brautigan.net/graphics/machines/machines-loudspeaker.gif) -- Richard Brautigan poem, January 1967 ... [Wikipedia article](https://en.wikipedia.org/wiki/All_Watched_Over_by_Machines_of_Loving_Grace)

- [**Aiko Services**](https://github.com/geekscape/aiko_services) ... [Platform](https://en.wikipedia.org/wiki/Computing_platform) / [framework](https://en.wikipedia.org/wiki/Software_framework) designed to support [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning), [media streaming](https://en.wikipedia.org/wiki/Streaming_media), [Internet Of Things](https://en.wikipedia.org/wiki/Internet_of_things) and [robotics systems](https://en.wikipedia.org/wiki/Robotics) by providing a coherent and consistent design across each of those technical domains
  - **Baked into the design is manipulating function calls as data** in the form of Messages ... which is aligned with [LLM tool / function calling](https://platform.openai.com/docs/guides/function-calling) ... and enables developers to focus on APIs (instead of [wire protocols](https://en.wikipedia.org/wiki/Wire_protocol))
  - [Design principles](https://en.wikipedia.org/wiki/Design_principles) include [lightweight](https://en.wikipedia.org/wiki/Lightweight_software), [composable](https://en.wikipedia.org/wiki/Composability), [distributed](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing), [embedded](https://github.com/geekscape/aiko_engine_mp), [extensible](https://en.wikipedia.org/wiki/Extensible_programming), [interactive](https://en.wikipedia.org/wiki/Interactivity#Computing_science), [observable](https://en.wikipedia.org/wiki/Observability_(software)), [streaming](https://en.wikipedia.org/wiki/Stream_processing) and [completely asynchronous](https://en.wikipedia.org/wiki/Asynchronous_method_invocation) for low-latency
  - "[On growing a language](https://www.cs.virginia.edu/~evans/cs655/readings/steele.pdf)" ([YouTube](https://www.youtube.com/watch?v=_ahvzDzKdB0)) -- [Guy L Steele Jr](https://en.wikipedia.org/wiki/Guy_L._Steele_Jr.), October 1998
  - "[Worse is Better](https://dreamsongs.com/WIB.html)" see section _2.1 The Rise of Worse is Better_ -- [Richard P. Gabriel](https://en.wikipedia.org/wiki/Richard_P._Gabriel), 1989 ... "there is a point where less functionality ("worse") is a preferable option ("better") in terms of practicality and usability" ... [Wikipedia article](https://en.wikipedia.org/wiki/Worse_is_better)

- **Actor**(Service) ... An implementation of the [**Actor Model**](https://en.wikipedia.org/wiki/Actor_model) ([Carl Hewitt](https://en.wikipedia.org/wiki/Carl_Hewitt), 1973) for [distributed computing](https://en.wikipedia.org/wiki/Distributed_computing) using [asynchronous Messages](https://en.wikipedia.org/wiki/Message_passing#Asynchronous_message_passing)
  - An Actor is-a Service, which means it can join a distributed system, be discovered and interacted with remotely

- [**Agent**](https://en.wikipedia.org/wiki/Software_agent)(Actor) ... A software component that has [agency](https://en.wikipedia.org/wiki/Agency_(philosophy)) and the ability to act [autonomously](https://en.wikipedia.org/wiki/Autonomous_agent) with [self-managing characteristics](https://en.wikipedia.org/wiki/Autonomic_computing) ... such as [goals](https://en.wikipedia.org/wiki/Goal), [reasoning](https://en.wikipedia.org/wiki/Reasoning_system), [self-awareness](https://en.wikipedia.org/wiki/Self-awareness) and [self-reflection](https://en.wikipedia.org/wiki/Reflective_programming) ... plus Memory
  - [All Agents are programs, but not all programs are Agents](https://en.wikipedia.org/wiki/Software_agent#Distinguishing_agents_from_programs)
  - See [Cognitive Architectures for Language Agents (COALA)](https://arxiv.org/pdf/2309.02427), effectively an OODA Loop for Agents
  - An Agent is-an Actor (or a Pipeline), which allows it to be discovered and interacted with ... just like any other distributed Actor

- **Component** ... Is a [composable](https://en.wikipedia.org/wiki/Composability) collection of [aspects](https://en.wikipedia.org/wiki/Aspect_(computer_programming)), i.e software building blocks, supporting [Aspect Oriented Programming (AOP)](https://en.wikipedia.org/wiki/Aspect-oriented_programming) with clearly defined [Interfaces](https://en.wikipedia.org/wiki/Interface_(computing)) and implementation

- [**Distributed System**](https://en.wikipedia.org/wiki/Distributed_computing) ... software that deals with the [8 Fallacies of Distributed Computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing), where any design gaps or implementation flaws lead to fragility, inefficiency and usually total failure.  Aiko Services is [reactive](https://en.wikipedia.org/wiki/Reactive_programming), [push](https://en.wikipedia.org/wiki/Push_technology), [message-driven](https://en.wikipedia.org/wiki/Distributed_computing#Reactive_distributed_systems) and utilizes the [PACELC theorem](https://en.wikipedia.org/wiki/PACELC_theorem) (2010) choosing PC/EL (see [Eventual Consistency](https://en.wikipedia.org/wiki/Eventual_consistency)), an extension of the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem) (1998).  [Stream processing](https://en.wikipedia.org/wiki/Stream_processing) is supported and preferred.
  - Future goal: Support the [Kappa architecture](https://en.wikipedia.org/wiki/Lambda_architecture#Kappa_architecture)

- [**Emergent behavior**](https://en.wikipedia.org/wiki/Emergence) ... where a [more complex entity has properties that its individual parts do not have on their own](https://plato.stanford.edu/entries/properties-emergent), e.g bee hives or termite mounds.  This might also apply to [properties of the mind](https://en.wikipedia.org/wiki/Emergentism)

- [**Eventual Consistency**](https://en.wikipedia.org/wiki/Eventual_consistency) ... one of many data [consistency models](https://en.wikipedia.org/wiki/Consistency_model) in a distributed system.  Supporting the PACELC model and selecting PC/EL, means for normal conditions, i.e network is available (not partitioned) that Eventual Consistency provides the low-latency (EL) goal with consistency occurring within a second or so

- [**LISP**](https://en.wikipedia.org/wiki/Lisp_(programming_language)) ... Early programming language that is the "[Maxwell’s Equations of Software](https://www.righto.com/2008/07/maxwells-equations-of-software-examined.html)" -- [Alan Kay](https://en.wikipedia.org/wiki/Alan_Kay)
  - LISP, like [Smalltalk](https://en.wikipedia.org/wiki/Smalltalk) ... is [turtles all the way down](https://en.wikipedia.org/wiki/Turtles_all_the_way_down) !
  - [How to bootstrap your computer from absolute zero](https://www.gnu.org/software/mes/manual/html_node/LISP-as-Maxwell_0027s-Equations-of-Software.html)
  - [High-level language in a 512-byte boot sector](https://justine.lol/sectorlisp2)

- [**Memory**](https://en.wikipedia.org/wiki/Memory) ... [Agent memory](https://neerajku.medium.com/memory-service-for-agentic-applications-299741621abf) considered as [Short-term memory](https://en.wikipedia.org/wiki/Short-term_memory), [Working memory](https://en.wikipedia.org/wiki/Working_memory) and [Long-term memory](https://en.wikipedia.org/wiki/Long-term_memory) (both [Explicit](https://en.wikipedia.org/wiki/Explicit_memory) and [Implicit](https://en.wikipedia.org/wiki/Implicit_memory)) ... with [orthogonal persistence](https://en.wikipedia.org/wiki/Persistence_(computer_science))
  - See [Episodic memory](https://en.wikipedia.org/wiki/Episodic_memory), [Procedural memory](https://en.wikipedia.org/wiki/Procedural_memory), [Semantic memory](https://en.wikipedia.org/wiki/Semantic_memory) and [Sensory memory](https://en.wikipedia.org/wiki/Sensory_memory)

- [**Message**](https://en.wikipedia.org/wiki/Message_passing) ... Function calls are automatically turned into Messages for remote invocation and other purposes
  - Messages are the most important concept in the [Actor Model](https://en.wikipedia.org/wiki/Actor_model), [Message Oriented Middleware](https://en.wikipedia.org/wiki/Message-oriented_middleware) and the [Smalltalk programming language](https://wiki.c2.com/?AlanKayOnMessaging)

- [**MQTT**](https://mqtt.org) ... Is a light-weight, asynchronous, [topic-based publish-subscribe](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) message bus, which is the default [transport layer](https://en.wikipedia.org/wiki/Transport_layer) protocol used by Aiko Services
  - [OASIS](https://en.wikipedia.org/wiki/OASIS_(organization)) standard messaging protocol for the [Internet of Things (IoT)](https://en.wikipedia.org/wiki/Internet_of_things)
  - [mosquitto](https://mosquitto.org) is a robust open-source implementation of an MQTT server (broker)

- [**OODA Loop**](https://en.wikipedia.org/wiki/OODA_loop) ... Iterative cycle of control and feedback based on Observe, Orient, Decide and Act
  - See [Cognitive Architectures for Language Agents (COALA)](https://arxiv.org/pdf/2309.02427)

- [**Physical embodied A.I**](https://cacm.acm.org/blogcacm/a-brief-history-of-embodied-artificial-intelligence-and-its-future-outlook) ... [embodied cognitive science](https://en.wikipedia.org/wiki/Embodied_cognitive_science) explores using physical entities, like robots, to determine how their capabilities and environment shape [embodied cognition](https://en.wikipedia.org/wiki/Embodied_cognition) ... potentially pushing the boundaries of Agents and multimodal LLMs

- **Pipeline**(PipelineElement) ... Distributed [data-flow programming](https://en.wikipedia.org/wiki/Dataflow_programming) graph ... composed of PipelineElements
  - A Pipeline is-a PipelineElement, which enables Pipelines to be made out of other Pipelines (as a hierarchy)

- [**PipelineDefinition**](https://github.com/geekscape/aiko_services/wiki/PipelineDefinition) ... Describes how to construct a Pipeline

- **PipelineElement**(Actor) ... One of many individual processing components that are linked together to build a Pipeline
  - A PipelineElement is-an Actor, which allows it to be discovered and interacted with ... just like any other distributed Actor

- "[**Programming as Theory Building**](https://pages.cs.wisc.edu/~remzi/Naur.pdf)" -- [Peter Naur](https://en.wikipedia.org/wiki/Peter_Naur), 1985 ... in which a programmer (or a team collectively) dynamically and iteratively gains insights (builds theory) regarding the problem domain, the solution space and a mapping between them

- **Registrar**(Service) ... A Service for discovering other Services ... which includes Actors, Pipelines and PipelineElements
  - The Registar is-a Service, so it too can be discovered and interacted with remotely

- [**S-Expressions**](https://en.wikipedia.org/wiki/S-expression) ... Source code format for LISP programs, data structure representations and Message payloads
  - [WebAssembly Text format (WAT)](https://developer.mozilla.org/en-US/docs/WebAssembly/Understanding_the_text_format) uses S-Expressions !

- **Service**(Component) ... Lowest level [distributed component](https://en.wikipedia.org/wiki/Service-oriented_architecture) in Aiko Services, which can be discovered via the Registrar and interacted with remotely
  - Services can be _local_ (many in a single process) or _remote_ (distributed across many processes and/or hosts)
  - A Service is-a Component, which means it can be [composed](https://en.wikipedia.org/wiki/Composability) of one or more [aspects](https://en.wikipedia.org/wiki/Aspect_(computer_programming)) (software building blocks)

- [**Smalltalk**](https://en.wikipedia.org/wiki/Smalltalk) ... Influential programming language, e.g introduced the modern desktop user interface, [WIMP](https://en.wikipedia.org/wiki/WIMP_(computing)) and [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG).  Smalltalk continues to live on as [Squeak](https://en.wikipedia.org/wiki/Squeak)
  - Smalltalk relies on [Messages as an important concept](https://wiki.c2.com/?AlanKayOnMessaging)
  - Smalltalk, like [LISP](https://en.wikipedia.org/wiki/Lisp_(programming_language)) ... is [turtles all the way down](https://en.wikipedia.org/wiki/Turtles_all_the_way_down) !

- **Software 1.0, 2.0, 3.0** ... Eras of how we develop software, where [Andrej Karpathy](https://en.wikipedia.org/wiki/Andrej_Karpathy) [describes software 2.0 versus 1.0](https://karpathy.medium.com/software-2-0-a64152b37c35) and then [Chris Olah](https://colah.github.io) [muses about software 3.0](https://x.com/ch402/status/1273765062633639936) ([expanded details](https://medium.com/@itamar_f/software-3-0-the-era-of-intelligent-software-development-acd3cafe6cd7))
  - Software 1.0 ... From 1938 [electro-mechanical computer](https://en.wikipedia.org/wiki/Z1_(computer)) and 1945 [electronic computer](https://en.wikipedia.org/wiki/ENIAC) onwards ... traditional human only design and implementation
  - Software 2.0 ... From 2012 [AlexNet CNN](https://en.wikipedia.org/wiki/AlexNet) onwards ... humans training [predictive Machine Learning (ML) models](https://en.wikipedia.org/wiki/Deep_learning)
  - Software 3.0 ... From 2017 [Transformer](https://en.wikipedia.org/wiki/Attention_Is_All_You_Need) [LLM](https://en.wikipedia.org/wiki/Large_language_model) onwards ... collaboration between humans and [generative LLM](https://en.wikipedia.org/wiki/Large_language_model) ... plus [predictive ML models](https://en.wikipedia.org/wiki/Deep_learning)

- [**Stanford University Encyclopedia of Philosophy**](https://plato.stanford.edu/contents.html) ... handy reference for [cognitive science details](https://plato.stanford.edu/entries/cognitive-science)

- [**Subsumption Architecture**](https://en.wikipedia.org/wiki/Subsumption_architecture) ... [reactive](https://en.wikipedia.org/wiki/Reactive_programming) [robotic architecture](https://en.wikipedia.org/wiki/Robotic_architectures) for [behavior-based robotics](https://en.wikipedia.org/wiki/Behavior-based_robotics), which decomposes overall behavior into a [hierarchy of sub-behaviors](https://en.wikipedia.org/wiki/Hierarchical_control_system).  Early extensive exploration of Physical Embodied A.I
  - Potentially results in [emergent behaviour](https://en.wikipedia.org/wiki/Emergence)

- [**Theory of mind**](https://en.wikipedia.org/wiki/Theory_of_mind) ... capacity to understand other people's [mental state](https://en.wikipedia.org/wiki/Mental_state) ... especially that their beliefs, desires, emotions, intentions and thoughts may be different from one's own