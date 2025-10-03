# OSP-Introduction-and-Paradigm-Shift

Object-Spatial Programming (OSP) – JacLang Overview
Introduction

Object-Spatial Programming (OSP) is the core paradigm that differentiates JacLang from traditional programming languages. It introduces a fundamental shift in how computation interacts with data by allowing logic to move through a persistent, interconnected graph of data—rather than pulling data into a centralized logic block.

This model aligns naturally with modern AI and distributed systems, offering greater scalability, maintainability, and expressiveness.

From Object-Oriented Programming (OOP) to OSP

In traditional Object-Oriented Programming (OOP):

Data is retrieved and sent to the logic for processing.

Objects are typically static, and methods are invoked directly on them.

In Object-Spatial Programming (OSP):

Computation (via walkers) travels to the data itself.

Data is organized into a dynamic graph of interconnected nodes and edges.

Logic operates locally at each data point, enabling distributed processing.

Entry Point in JacLang: with entry

Jac replaces Python’s if __name__ == "__main__" block with the with entry block.

with entry is the starting point of a Jac program.

When invoked, it creates a root node in the graph.

All nodes and edges created within this block become part of the graph, enabling traversal, querying, and computation via walkers.

Core OSP Concepts
Nodes

Represent stateful entities that hold data.

Comparable to classes or objects in OOP, but exist within a graph context.

Edges

Represent directional or bidirectional relationships between nodes.

Can have properties and support complex graph structures.

Edges are first-class citizens in JacLang.

Graph

A persistent, traversable structure composed of interconnected nodes and edges.

The program begins at the root node and expands outward through connections.

Walkers: Computation that Moves

Walkers are the primary mechanism for computation in JacLang. Unlike static methods in OOP, walkers are mobile agents that traverse the graph and execute logic as they encounter data.

Walkers can:

Maintain internal state using has fields.

React to specific node or edge types using can methods.

Make decisions at runtime based on data encountered.

Dynamically control their path using the visit statement.

Graph Traversal with visit

The visit statement directs how a walker moves through the graph. It leverages edge selectors to specify the path:

Syntax	Description
visit [-->];	Move forward along all outgoing edges
visit [<--];	Move backward along all incoming edges
visit [-->-->];	Move two steps forward in succession

This enables highly flexible and expressive traversal patterns for even the most complex graph structures.

Paradigm Shift: From Centralized Logic to Distributed Computation

JacLang embodies the shift from "data to computation" to "computation to data." Instead of moving large volumes of data to a centralized processor, Jac sends walkers to process data locally. This model:

Aligns with real-world relationships and data structures

Reduces unnecessary data transfer

Enables local decision-making and logic execution

Facilitates scalable, parallel graph traversal and processing

Summary of Key Concepts
Core Components

Nodes: Store data and respond to visitors

Edges: Define relationships between nodes

Graph: A dynamic structure representing your application’s data space

Walkers: Mobile computation units that traverse and process the graph

Advantages of OSP

Natural modeling of real-world systems using spatial relationships

Localized computation for efficiency and scalability

Separation of data, relationships, and behavior

Improved maintainability and clarity of codebases

Inherent support for distributed and parallel processing

This architectural model makes JacLang particularly well-suited for AI applications, knowledge graphs, spatial computing, simulations, and any domain where data relationships are as important as the data itself.