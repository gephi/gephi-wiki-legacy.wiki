This document compiles official Gephi Google Summer of Code 2013 proposals. You can propose other ideas by going on the forum and start the discussion.

The GSoC timeline can be found at: http://www.google-melange.com/gsoc/events/google/gsoc2013

## Official proposals

### GraphStore benchmark and tuning

This idea proposes to optimize and tune GraphStore based on a serie of new well-defined benchmarks.

* Difficulty: Medium
* Required skills: Java, Data Structures, Profiling
* Assigned Mentor: Mathieu Bastian

GraphStore is a work-in-progress redesign of Gephi core graph structure. Our aim is to design an efficient, yet simple and powerful in-memory graph structure. The graph structure is the core of the software and need to be very fast and compact in memory. As we're making progress on the code we need to evaluate the impact on performance and memory usage. Therefore, we need a set of well-defined benchmarks to test how quick operations (ex: adding nodes, iterating over the edges...) are and detect possible bottlenecks. Based on the benchmarks learning, the student will optimize the code and implement more efficient solution where it matters the most.
The following benchmarks should be developed:

* Memory usage for different types of graphs and features. Different types of graphs and different size should be tested and compared.
* CPU speed to most common operations: iterations, adding and deletion nodes, updating attributes. Measures could be combined in throughput charts where the X axis is the number of elements in the graph and Y the time.
* Impact on memory usage for important features like graph observation, views and dynamic attributes.

#### A roadmap proposal

* Define the benchmarks specification in details and compare to other graph-related benchmarks.
* Learn how to write good Java benchmarking code and set up the framework.
* Implement the benchmark and test it against GraphStore.
* Draw conclusions and requirements from the analysis of the data.
* Implement a few key optimizations in the code and compare results.
* Format and present the benchmarks on the project web page so others can see the work and reproduce the results.

#### Resources

* Announcement on the blog. [link](https://blog.gephi.org/2013/rebuilding-gephis-core-for-the-0-9-version/).
* Work in progress graphdb-benchmark. [link](https://code.google.com/p/graphdb-bench/).

