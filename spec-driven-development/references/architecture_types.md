## Architecture types

Below we list all the available architecture types.
In the following, we focus on modules (relatively small parts of the code) and core components (relatively large logical blocks of the code) while describing architecture types.
Note that each architecture type is accompanied with a list of instructions for "Overall Solution Design" section filling.

### Layered architecture

The layered architecture is a technically partitioned architecture (as opposed to domain-partitioned architecture): components within the layered architecture type are organized into logical horizontal layers with each layer performing a specific role within the application.
Basically, each layer forms an abstraction around the work that needs to be done to satisfy a particular business request.

Most of layered architectures consist of four standard layers: *Presentation* (e.g., handling all UI and browser communication logic), *Business* (executing specific business rules associated with the request), *Persistence* (providing data and saving data) and *Database*.
Model-View-Controller also belongs to this architecture where Model = Persistence, View = Presentation, Controller = Business.

**Instructions for section "Overall Solution Design"**:
1. Use mermaid's flowchart with subgraphs in section "High-level design" where each layer is presented as a subgraph and each layer's component is a box in its subgraph. Arrows between components should be associated with actual calls or data access.
2. Subsection "Core components" should have a two-level hierarchy: layers are at the first level and components are at the second level.

### Modular monolith architecture

The modular monolith architecture is a domain-partitioned architecture (as opposed to technically partitioned architecture): components within the modular monolith architecture are organized by *domains*.
By a "domain", we understand a specific business activity/functionality (e.g., orders, payments, notifications).
Each component should expose its own interface and communication between the components should be organized via *mediators* (one of the classical design patterns).

It is typical for the components to have some of shared functionality: it is moved to the `common` component living outside of any domain.

**Instructions for section "Overall Solution Design"**:
1. Use mermaid's flowchart with subgraphs in section "High-level design" where each domain is presented as a subgraph and each domain's component is a box in its subgraph. Arrows between components should be associated with actual calls or data access.
2. Subsection "Core components" should have a two-level hierarchy: domains are at the first level and components are at the second level.
3. Seek to decouple components and domains by using mediators which must also be present in both subsections.

### Pipeline architecture

The pipeline architecture is applied when the software functionality can be expressed as a chain (or graph) of subsequent discrete steps.
Each step encapsulates some specific functionality and is called a *filter*.
Filters are strictly decoupled from each other and typically stateless.
Data between steps (filters) is transferred via *pipes*.
Importantly, pipes are meant to be unidirectional only - if bidirectional communication turns out be necessary, this is a good indication that the pipeline architecture might not be the right choice.

The whole pipeline is run by an *orchestrator* which simply runs filters and pipes in a specific order without introducing any additional filter-like or pipe-like logic.

We define the following filter types:
- *Producer* - the starting point of a process which takes/collects/produces/generates input data
- *Transformer* - accepts an input, perfroms a transformation and returns an output. We also subclass transformers into:
  - *Map* - a transformer which modified the input data item-wise thereby preserving the data volume (e.g., the number of items in the input data)
  - *Sieve* - a transformer which removes some of the input data item-wise thereby shrinking the data volume but keeping the remaining items untouched
  - *Reducer* - a transformer which the whole input data into a completely different structure, typically a single item of a different type
- *Tester* - accepts input, test it according to one or more criteria and then optionally produce output based on the test. A tester filter acts as a switch and allow for branching and early exiting 
- *Consumer* - the termination point for the pipeline flow. Consumers persist the final result to a database, display it and send it somewhere.

**Instructions for section "Overall Solution Design"**:
1. Use mermaid's flowchart in section "High-level design" to desribe a single pipeline in the project. There should be as many separate flowcharts as many pipelines the project has; each flowchart should thereby be explicitly linked to its own orchestrator. No need to use subgraphs. Each filter is presented as a box and each pipe is presented as an arrow connecting one box to another. If there are different types of pipes, these types should be represented by different arrow line types.
2. Subsection "Core components" should list and describe all the orchestrators, pipes and filters.

### Microkernel architecture

### Service-based architecture

### Event-drivent architecture

### Space-based architecture

### Orchestration-driven service-oriented architecture

### Microservices architecture
