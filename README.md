# HCCN v2.0 — Knowledge-Centric Cognitive Architecture

## Overview

HCCN v2.0 introduces a redesigned internal knowledge architecture in which
relationships originate from specific pieces of knowledge rather than directly
from neurons.

The fundamental structure is:

    Neuron
       ↓
    SubInformation
       ↓
    Synapse
       ↓
    Target Neuron

This design makes the individual piece of knowledge responsible for its
semantic relationships, allowing traversal to operate through knowledge
rather than treating the network as a conventional node-to-node graph.

---

## Core Architecture

A neuron represents a contextual knowledge concept.

Each neuron contains three primary layers:

    Neuron
    ├── Metadata
    ├── Core Knowledge
    └── Sub Information
           ├── SubInformation
           │     └── Synapses
           │            └── Target Neuron
           │
           └── SubInformation
                 └── Synapses
                        └── Target Neuron

### 1. Metadata

Metadata describes the neuron itself and contains system-level information
associated with the concept.

Examples include:

- Creation information
- Neuron identification
- Contextual attributes
- Priority
- Domain information

### 2. Core Knowledge

Core knowledge contains the contextual information describing what the
neuron represents.

For example:

    Neuron: Bird

    Core Knowledge:
        - vertebrate
        - warm-blooded
        - has feathers
        - biological organism

Core knowledge provides the primary context of the neuron.

### 3. SubInformation

SubInformation represents a specific piece, aspect, property, capability,
component, or relationship-relevant item within the neuron's knowledge.

Each SubInformation object has its own identity and semantic information.

It contains:

- UUID
- Name / key
- Content
- Semantic type
- Confidence
- Outgoing synapses

Example:

    Bird
    │
    └── SubInformation
          ├── name: "wings"
          ├── semantic_type: "physical_structure"
          ├── confidence: 0.99
          └── synapses

This allows individual pieces of knowledge to participate independently
in the network.

---

## Synapse Architecture

In HCCN v2.0, a synapse does not directly belong to a neuron.

Instead, a synapse belongs to a specific SubInformation object.

The relationship is:

    SubInformation
          │
          └── Synapse
                 │
                 └── Target Neuron

A Synapse contains:

- UUID
- Synapse type
- Weight
- Target neuron UUID
- Relationship metadata

A Synapse intentionally does not contain a `source_uuid`.

The source is structurally determined by the SubInformation that owns the
synapse.

This prevents the synapse from declaring a source that is inconsistent with
its actual location in the knowledge structure.

---

## Example

Consider the statement:

    Birds have wings.

HCCN represents this concept as:

    Bird Neuron
    │
    └── SubInformation: "wings"
           │
           └── Synapse
                 ├── type: HAS_PART
                 ├── weight: 0.99
                 └── target_uuid
                       ↓
                   Wings Neuron

The connection is therefore not:

    Bird → Wings

Instead, it is:

    Bird
      ↓
    "wings"
      ↓
    HAS_PART
      ↓
    Wings

The traversal engine can therefore identify not only which concepts are
connected, but also which specific piece of knowledge establishes the
connection.

---

# Knowledge-Centric Traversal

The v2.0 architecture is designed to support knowledge-centric traversal.

A traversal can follow:

    Current Neuron
          ↓
    Metadata
          ↓
    Core Knowledge
          ↓
    Relevant SubInformation
          ↓
    Synapse
          ↓
    Target Neuron
          ↓
        Repeat

This differs from conventional graph traversal, where the fundamental
operation is generally:

    Node → Edge → Node

HCCN instead emphasizes:

    Knowledge → Relationship → Knowledge

This provides the structural foundation for a future query-aware and
intent-driven traversal engine.

---

# Global Indexing

HCCN maintains global indices for efficient access to its knowledge
structures.

### Neuron indices

- UUID index
- Name index
- Type index

### Knowledge indices

- SubInformation UUID index
- Synapse UUID index

These indices allow the Brain manager to locate neurons, individual pieces
of SubInformation, and synapses without requiring a complete graph scan.

---

# Brain Manager

The `Brain` class acts as the central manager of the HCCN structure.

It is responsible for:

- Creating neurons
- Registering neurons
- Maintaining neuron indices
- Creating SubInformation
- Maintaining the SubInformation index
- Creating semantic connections
- Maintaining the Synapse index
- Removing synapses
- Removing SubInformation
- Removing neurons
- Cleaning incoming relationships
- Verifying graph integrity

Connections are created using a SubInformation as the source:

    brain.connect_sub_information(
        source_sub_information_uuid=...,
        target_neuron_uuid=...,
        synapse_type="HAS_PART",
        weight=0.99
    )

This enforces the HCCN v2.0 relationship model.

---

# Data Integrity

HCCN v2.0 includes graph-level integrity verification.

The integrity system checks:

- Neuron UUID consistency
- Neuron index consistency
- SubInformation registration
- Synapse registration
- Synapse ownership
- Target neuron existence
- Index consistency after deletion

The architecture therefore maintains both the hierarchical knowledge structure
and the global indices required to access it.

---

# Serialization

The v2.0 objects support serialization through:

    to_dict()

and reconstruction through:

    from_dict()

The serialized hierarchy preserves:

    Neuron
      ├── Metadata
      ├── Core Knowledge
      └── SubInformation
            └── Synapses
                  └── Target UUID

Synapses store target UUIDs rather than direct Python object references.

This keeps the representation suitable for persistent storage and later
reconstruction of the complete HCCN structure.

---

# Design Principles

HCCN v2.0 is built around several principles:

### 1. Knowledge is more granular than a neuron

A neuron represents a contextual concept, while SubInformation represents
specific pieces of knowledge within that concept.

### 2. Relationships originate from knowledge

A relationship is attached to the specific SubInformation that establishes
it.

### 3. Neurons provide context

The neuron provides the larger conceptual context in which its individual
pieces of knowledge exist.

### 4. Relationships are semantic

Synapses contain explicit relationship types and weights rather than being
anonymous graph edges.

### 5. Traversal should follow knowledge

The architecture is designed so that future traversal mechanisms can select
relevant SubInformation before following a relationship.

### 6. Global indexing and hierarchical structure coexist

HCCN combines hierarchical knowledge organization with indexed access to
individual entities.

---

# Current Architecture

The current HCCN v2.0 architecture consists of:

    HCCN
    │
    ├── Brain
    │
    ├── Neuron
    │     ├── Metadata
    │     ├── Core Knowledge
    │     └── SubInformation[]
    │             └── Synapse[]
    │
    ├── SubInformation
    │     ├── UUID
    │     ├── Name
    │     ├── Content
    │     ├── Semantic Type
    │     ├── Confidence
    │     └── Synapses
    │
    └── Synapse
          ├── UUID
          ├── Type
          ├── Weight
          ├── Target UUID
          └── Metadata

---

# Development Roadmap

The v2.0 architecture provides the foundation for the next HCCN components.

Planned development sequence:

1. Core architecture validation
2. Persistent save/load system
3. Extended integrity testing
4. Basic graph traversal
5. Knowledge-centric traversal
6. Query-intent detection
7. Intent-aware traversal strategies
8. Cognitive retrieval experiments
9. Large-scale benchmarking

The long-term objective is to investigate whether a knowledge-centric
representation can provide a useful foundation for AI systems that require
structured retrieval, contextual reasoning, and semantic traversal.

---

# HCCN v2.0 Architectural Principle

The central idea of HCCN v2.0 can be summarized as:

    A neuron represents a context.
    Core knowledge describes that context.
    SubInformation represents individual pieces of knowledge.
    Synapses connect those pieces of knowledge to other concepts.

Therefore:

    Neuron → Context
    Core Knowledge → Contextual Knowledge
    SubInformation → Specific Knowledge
    Synapse → Semantic Relationship
    Target Neuron → Next Concept

The resulting traversal structure is:

    Context
       ↓
    Knowledge
       ↓
    Relationship
       ↓
    Concept
       ↓
    Knowledge
       ↓
    Relationship
       ↓
    ...

This knowledge-centric structure forms the architectural foundation of
HCCN v2.0.