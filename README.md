# Shannon Six Keys - AI Code Development Meta-Cognition Framework

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-Apache%202.0-green.svg" alt="License">
  <img src="https://img.shields.io/badge/AI-Coding-orange.svg" alt="AI Coding">
</p>

> Transforming Claude Shannon's six problem-solving keys into a practical AI coding methodology

## 🎯 Overview

This skill transforms Claude Shannon's six problem-solving keys into a practical AI coding methodology. When facing complex programming tasks, AI applies these six thinking methods systematically before generating code, transforming from a "code generator" into a "thinking partner."

## 🗝️ The Six Keys

| Key | Core Question | Application |
|-----|---------------|-------------|
| **Simplify** | What's the core? | Strip away irrelevant details, solve simplified version first |
| **Reformulate** | Another perspective? | Rephrase from different paradigms (OOP, FP, Reactive) |
| **Generalize** | Known pattern? | Elevate to general problem, apply classic solutions |
| **Decompose** | Small steps? | Break into independent subtasks, implement incrementally |
| **Proliferate** | Backwards from goal? | Assume solution exists, derive prerequisites backwards |
| **Analogize** | Similar elsewhere? | Find cross-domain analogies, borrow proven solutions |

## 🚀 Quick Start

### Installation

Copy the `SKILL.md` file to your AI agent's skills directory:

```bash
# For Trae IDE
cp SKILL.md ~/.trae/skills/shannon-six-keys/

# For Cursor
cp SKILL.md ~/.cursor/skills/shannon-six-keys/

# For Claude Code
cp SKILL.md ~/.claude/skills/shannon-six-keys/
```

### Usage

The skill is automatically invoked when:
- Facing complex coding tasks
- Debugging difficult issues
- Designing system architecture
- Need deep problem-solving approach

## 📖 Detailed Guide

### 1. Simplification (简化)

**Definition**: Strip away irrelevant details, extract the core problem.

**Example**:
```
Before: "Design a high-concurrency order system with caching, persistence, and distributed locks"
After:  "First, implement order creation and state transition only"
```

**Prompt Template**:
```
"First, ignore all peripheral components and focus on core business logic.
Generate a code snippet with only the most basic functionality,
then progressively add other features."
```

### 2. Reformulation (重述)

**Definition**: Rephrase the problem from different perspectives.

**Multiple Perspectives**:
- **OOP**: "How to encapsulate with classes?"
- **Functional**: "How to compose with pure functions?"
- **Data Flow**: "How does data transform?"
- **Event-Driven**: "What events trigger actions?"
- **State Machine**: "What states exist?"

### 3. Generalization (泛化)

**Definition**: Elevate specific problems to general ones.

| Specific Problem | General Problem | Classic Solution |
|-----------------|-----------------|------------------|
| Multiple WebSocket connections | Connection Pool | Pool pattern |
| Order state changes | State Machine | State pattern |
| Multiple cache layers | Cache Coherence | Cache strategies |
| Task distribution | Load Balancing | Scheduling algorithms |

### 4. Decomposition (分解)

**Definition**: Break large problems into small steps.

**Template**:
```
Phase 1: Core Interface
  - Task 1.1: Define data structures
  - Task 1.2: Create interfaces
  - Task 1.3: Write unit tests

Phase 2: Core Implementation
  - Task 2.1: Implement core logic
  - Task 2.2: Add error handling
  - Task 2.3: Integration tests
```

### 5. Proliferation (繁衍)

**Definition**: Assume the solution exists, derive required conditions backwards.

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

### 6. Analogy (类比)

**Definition**: Find similar structures across domains.

| Problem Domain | Analogy Domain | Borrowed Solution |
|---------------|----------------|-------------------|
| Task scheduling | OS process scheduling | Multi-level feedback queue |
| Rate limiting | Traffic control | Token bucket algorithm |
| Cache eviction | Memory management | LRU/LFU algorithms |
| Circuit breaker | Electrical systems | Fuse pattern |

## 🔄 Application Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Shannon's Six Keys Workflow                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: SIMPLIFY    → What is the absolute core?               │
│  Step 2: REFORMULATE → How would this look from other views?    │
│  Step 3: GENERALIZE  → Is this a known pattern?                 │
│  Step 4: DECOMPOSE   → What are the independent sub-problems?   │
│  Step 5: PROLIFERATE → What must be true for solution to work?  │
│  Step 6: ANALOGIZE   → What similar problems exist elsewhere?   │
│                                                                 │
│  THEN: Generate Code with Full Understanding                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 💡 Benefits

| Dimension | Improvement |
|-----------|-------------|
| **Deep Thinking** | AI shows reasoning process, not just answers |
| **Innovation** | Analogy and reformulation spark creative solutions |
| **Robustness** | Decomposition and proliferation ensure thorough validation |
| **Explainability** | Each step has clear rationale |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Based on Claude Shannon's problem-solving methodology
- Inspired by the need for "thinking AI" vs "executing AI"

---

<p align="center">
  Made with ❤️ for the AI Coding Community
</p>
