---
name: "shannon-six-keys"
description: "Shannon's six thinking keys for AI coding: Simplification, Reformulation, Generalization, Decomposition, Proliferation, Analogy. Invoke when facing complex coding tasks, debugging, architecture design, or need deep problem-solving approach."
---

# Shannon's Six Keys - AI Code Development Meta-Cognition Framework

This skill transforms Claude Shannon's six problem-solving keys into a practical AI coding methodology. When facing complex programming tasks, apply these six thinking methods systematically before generating code.

---

## Core Philosophy

These six keys transform AI from a "code generator" into a "thinking partner" that approaches problems like a top-tier programmer.

---

## The Six Keys

### 1. Simplification (简化)

**Definition**: Strip away irrelevant details, extract the core problem, solve the simplified version first, then gradually restore complexity.

**When to Apply**:
- Complex requirements with many features
- Debugging unknown issues
- System design with multiple components

**Application Process**:
1. Identify the absolute minimum viable functionality
2. Generate code for the core logic only
3. Test the simplified version
4. Gradually add peripheral features

**Prompt Template**:
```
"First, ignore all peripheral components and focus on core business logic.
Generate a code snippet with only the most basic functionality,
then progressively add other features."
```

**Example**:
- Before: "Design a high-concurrency order system"
- After: "First, implement order creation and state transition only"

---

### 2. Reformulation (重述)

**Definition**: Rephrase the problem from different perspectives to break mental fixation.

**When to Apply**:
- Stuck on a problem
- Designing architecture
- Code review
- Finding optimal solution

**Multiple Perspectives**:

| Perspective | Question | Focus |
|-------------|----------|-------|
| **OOP** | "How to encapsulate with classes?" | Objects, inheritance, polymorphism |
| **Functional** | "How to compose with pure functions?" | Immutability, composition, side-effects |
| **Data Flow** | "How does data transform?" | Streams, pipelines, transformations |
| **Event-Driven** | "What events trigger actions?" | Events, handlers, async |
| **State Machine** | "What states exist?" | States, transitions, guards |

**Prompt Template**:
```
"Please describe this problem from three different design paradigms
(OOP, FP, Reactive) and compare their pros and cons."
```

---

### 3. Generalization (泛化)

**Definition**: Elevate specific problems to general ones, leverage mature theories or patterns.

**When to Apply**:
- Repeated similar problems
- Need scalable solution
- Learning from specific cases

**Pattern Recognition**:

| Specific Problem | General Problem | Classic Solution |
|-----------------|-----------------|------------------|
| Multiple WebSocket connections | Connection Pool | Pool pattern |
| Order state changes | State Machine | State pattern |
| Multiple cache layers | Cache Coherence | Cache strategies |
| Task distribution | Load Balancing | Scheduling algorithms |
| Concurrent access | Synchronization | Lock/MVCC patterns |

**Prompt Template**:
```
"Please abstract this into a more general computer science problem
(e.g., cache coherence, state machine, load balancing),
then provide code based on classic solutions in that domain."
```

---

### 4. Decomposition (分解)

**Definition**: Break large problems into small steps, progress incrementally.

**When to Apply**:
- Large feature development
- Complex refactoring
- Learning new technology
- Team collaboration

**Decomposition Steps**:
1. Identify major components
2. Define interfaces between components
3. Break each component into tasks
4. Prioritize by dependency
5. Implement incrementally

**Task Breakdown Template**:
```
Phase 1: Core Interface
  - Task 1.1: Define data structures
  - Task 1.2: Create interfaces
  - Task 1.3: Write unit tests

Phase 2: Core Implementation
  - Task 2.1: Implement core logic
  - Task 2.2: Add error handling
  - Task 2.3: Integration tests

Phase 3: Integration
  - Task 3.1: Connect components
  - Task 3.2: End-to-end tests
  - Task 3.3: Performance optimization
```

**Prompt Template**:
```
"Please break down this feature into 5-7 independent subtasks,
generate a runnable code snippet for each (with unit tests),
then show how to assemble them."
```

---

### 5. Proliferation / Backward Thinking (繁衍)

**Definition**: Assume the solution exists, derive required conditions backwards.

**When to Apply**:
- Designing from requirements
- Debugging unknown issues
- Security analysis
- Performance optimization

**Backward Design Process**:
1. Define the final output/experience
2. Identify required inputs for that output
3. Determine transformations needed
4. Design intermediate steps
5. Verify the chain

**Example - Report Generator**:
```
Final Output: Formatted PDF report
    ↑
Required: Data in specific structure
    ↑
Required: Aggregated metrics
    ↑
Required: Raw data from sources
    ↑
Required: Data collection logic
```

**Debugging Application**:
```
"If this bug is caused by X, then the code must satisfy condition Y.
Let me check if Y exists..."
```

**Prompt Template**:
```
"Assuming the final result is already achieved,
please derive backwards the prerequisites and code structure
necessary to implement that result."
```

---

### 6. Analogy (类比)

**Definition**: Find similar structures across domains, borrow existing solutions.

**When to Apply**:
- Novel problems
- Creative solutions needed
- Cross-domain learning
- UI/UX design

**Cross-Domain Analogies**:

| Problem Domain | Analogy Domain | Borrowed Solution |
|---------------|----------------|-------------------|
| Task scheduling | OS process scheduling | Multi-level feedback queue |
| Rate limiting | Traffic control | Token bucket algorithm |
| Cache eviction | Memory management | LRU/LFU algorithms |
| Load balancing | Traffic distribution | Round-robin, weighted algorithms |
| Circuit breaker | Electrical systems | Fuse pattern |
| Service discovery | DNS/Phone directory | Registry pattern |

**UI/UX Analogies**:
- Shopping cart → Physical cart behavior
- Progress bar → Download/install experience
- Notification → Alert/warning systems
- Search → Library catalog

**Prompt Template**:
```
"Please find a non-computer domain analogy (e.g., traffic, biology, economics)
to describe this problem, and provide code implementation based on
the mature mechanisms from that analogy."
```

---

## Application Workflow

### Before Generating Code

Apply the six keys systematically:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Shannon's Six Keys Workflow                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: SIMPLIFY                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ What is the absolute core of this problem?               │   │
│  │ Can I solve a simpler version first?                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  Step 2: REFORMULATE                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ How would this problem look from different paradigms?    │   │
│  │ What assumptions am I making?                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  Step 3: GENERALIZE                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Is this a known pattern/algorithm?                       │   │
│  │ What general problem class does this belong to?          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  Step 4: DECOMPOSE                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ What are the independent sub-problems?                   │   │
│  │ What is the minimal viable increment?                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  Step 5: PROLIFERATE (Backward)                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ What must be true for the solution to work?             │   │
│  │ Working backwards from the goal, what do I need?        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  Step 6: ANALOGIZE                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ What similar problems have been solved elsewhere?        │   │
│  │ Can I borrow a solution from another domain?             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           ↓                                     │
│  NOW: Generate Code with Full Understanding                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference Card

| Key | Core Question | When to Use |
|-----|---------------|-------------|
| **Simplify** | What's the core? | Complex requirements, debugging |
| **Reformulate** | Another perspective? | Stuck, designing, reviewing |
| **Generalize** | Known pattern? | Repeated problems, scalability |
| **Decompose** | Small steps? | Large features, refactoring |
| **Proliferate** | Backwards from goal? | Design, debugging, security |
| **Analogize** | Similar elsewhere? | Novel problems, creative solutions |

---

## Integration with Development Workflow

### For Code Generation
```
1. Simplify → Generate MVP first
2. Decompose → Break into testable units
3. Generalize → Apply design patterns
4. Generate → Write clean code
```

### For Debugging
```
1. Simplify → Create minimal reproduction
2. Reformulate → Check different hypotheses
3. Proliferate → Work backwards from symptom
4. Fix → Targeted solution
```

### For Architecture Design
```
1. Simplify → Core use cases only
2. Reformulate → Multiple architecture options
3. Generalize → Apply architectural patterns
4. Decompose → Module boundaries
5. Analogize → Learn from similar systems
6. Design → Complete architecture
```

---

## Benefits

- **Deep Thinking**: AI shows reasoning process, not just answers
- **Innovation**: Analogy and reformulation spark creative solutions
- **Robustness**: Decomposition and proliferation ensure thorough validation
- **Explainability**: Each step has clear rationale

---

## Version

v1.0 - Based on Claude Shannon's problem-solving methodology
