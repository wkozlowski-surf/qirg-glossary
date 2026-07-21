# Quantum Internet Terminology

A glossary of the core vocabulary of the quantum internet, grounded in the two QIRG RFCs.
Each entry carries a tag:

- **[QI]** — a term coined or given a specific meaning *for quantum networking*.
- **[QP]** — an established quantum-physics / quantum-information term the RFCs rely on.

Sources:
- **RFC 9340** — *Architectural Principles for a Quantum Internet*
- **RFC 9583** — *Application Scenarios for the Quantum Internet*

Entries are limited to terminology that is load-bearing for the architecture and recurs
across the documents. Sub-concepts are defined inside their parent term.

---

## 1. Foundational quantum-information concepts

- **Quantum state** *[QP]* — An abstract object that provides a *complete* description of a
  quantum-mechanical system at a moment in time; combined with the system's rules of
  evolution it describes the system at all times. The quantum analogue of "the values held
  by a string of bits."

- **Qubit (quantum bit)** *[QP]* — The fundamental unit of quantum information. Unlike a
  classical bit fixed at 0 or 1, a qubit's state can be a *superposition* `a|0> + b|1>`,
  where `a`, `b` are complex *probability amplitudes* (squared magnitudes give measurement
  probabilities, summing to 1) and `|0>`/`|1>` are the *basis states* in Dirac "ket"
  notation. The word denotes both the physical system storing the state (any degree of
  freedom of a photon or electron) and the abstract logical state.

- **Superposition** *[QP]* — The property that a qubit can exist in a linear combination of
  its basis states simultaneously, until measured.

- **Measurement** *[QP]* — Reading out a qubit, which irreversibly collapses its
  superposition into a basis state and destroys any entanglement it was part of. The outcome
  is a classical bit and is fundamentally random. Because reading a qubit destroys its state,
  the classical techniques of copying and inspection-based error detection cannot be applied
  — a central reason quantum-network architecture must differ from classical.

- **Entanglement** *[QP]* — A state of two or more qubits that cannot be described as the
  product of the individual qubits; their measurement outcomes are correlated more strongly
  than is classically possible. It is **the fundamental resource** and **fundamental
  service** of a quantum network. Entanglement is *monogamous* — two maximally entangled
  qubits cannot also be entangled with a third — which makes distributed entanglement an
  inherently private, untappable connection; and it cannot by itself carry information faster
  than light.

- **No-cloning theorem** *[QP]* — It is physically impossible to make an identical copy of an
  arbitrary unknown quantum state. This rules out signal amplification, retransmission, and
  copy-based error correction, and is the root cause of the quantum internet's distinctive
  design.

- **Fidelity** *[QP]* — A physical measure (between 0 and 1) of how close a produced quantum
  state is to the intended state; a proxy for state quality. Below ~0.5 the state is unusable.
  Applications specify a *minimum fidelity threshold* rather than demanding perfection —
  fidelity is part of the service the network delivers.

- **Decoherence** *[QP]* — The uncontrolled degradation of a qubit's fidelity through
  interaction with its environment; the reason stored quantum states are short-lived and must
  eventually be discarded.

---

## 2. Entanglement distribution

- **Bell pair / Bell state** *[QP]* — The four *maximally entangled* two-qubit states (e.g.
  `(|00>+|11>)/√2`) — "maximal" meaning the strongest possible non-classical correlation,
  which is why they are the standard building block. Any Bell pair converts to another by
  local single-qubit operations. Also called an **EPR pair**, or generically an *entangled
  pair*. Quantum connectivity reduces to *reliably distributing Bell pairs* between any two
  nodes; the Bell pair — not the packet — is the basic unit of networking, and it is
  undirected (no "upstream"/"downstream" end).

- **Quantum (state) teleportation** *[QP]* — A technique that transfers an unknown qubit
  state from sender to receiver by consuming a pre-shared Bell pair plus two classical bits,
  without physically sending the qubit through a quantum channel. Does not violate no-cloning
  (the original is destroyed), and cannot beat lightspeed because the two classical bits must
  travel over a classical channel.

- **Bell state measurement (BSM)** *[QP]* — The joint measurement of two qubits that is the
  core operation of both teleportation and entanglement swapping; it yields two classical
  bits which select the receiver's correction.

- **Flying qubit** *[QP/QI]* — A qubit encoded in a mobile carrier, typically a photon, used
  to *carry* entanglement across a link (low loss, but hard to store).

- **Matter qubit** *[QP/QI]* — A stationary qubit suitable for processing and storage, into
  which a flying qubit's state is transferred (via a *transducer*) for use.

- **Heralded entanglement generation** *[QI]* — Generating link-level entanglement by
  probabilistic, lossy attempts that announce (herald) success via a classical message, so
  attempts can be retried until one is confirmed — the basis of loss tolerance. The three
  basic schemes are **"at mid-point," "at source,"** and **"at both end-points."**

- **Entanglement swapping** *[QI]* — Combining the Bell pairs on two adjacent links by
  performing a Bell state measurement at the shared middle node, producing one longer-range
  Bell pair between the outer nodes. Repeated along a path, this is how long-distance
  entanglement is built, since amplification is forbidden by no-cloning. Unlike classical
  hop-by-hop forwarding, it is stateful and order-independent.

- **Entanglement distribution** *[QI]* — The end-to-end result of chaining link-level
  generation and entanglement swapping: two distant nodes come to share a high-fidelity Bell
  pair. The fundamental service a quantum network provides.

---

## 3. Error management

- **Entanglement distillation (purification)** *[QI]* — Producing one higher-fidelity Bell
  pair from two or more lower-fidelity pairs, by using the extra pair(s) as a "test tool";
  on a successful parity test, confidence in the survivor rises. Cheap on resources but
  incurs round-trip classical-communication delays.

- **Quantum error correction (QEC)** *[QP]* — Encoding a *logical qubit* across several noisy
  *physical (raw) qubits* so that state errors and lost qubits can be corrected locally,
  without classical signalling between nodes — at the cost of high qubit overhead and high
  initial fidelity.

- **Classical signalling** *[QI]* — The classical bits that distributed quantum protocols
  must exchange (swap/measurement outcomes, heralds, distillation coordination). Its
  *direction* (bi-directional / uni-directional / none) is what defines the network
  "generations," and its round-trip delays dominate performance over distance.

---

## 4. Network architecture and elements

- **Quantum node** *[QI]* — Any device based on quantum information technology participating
  in a quantum network. A node that can *only* communicate classically with another quantum
  node is **not** a member of a quantum network.

- **Quantum network** *[QI]* — A collection of nodes able to exchange qubits and distribute
  entangled states among themselves. It is the transmission of qubits — not mere classical
  connectivity — that distinguishes a genuine quantum network from quantum computers linked
  by a classical network.

- **Quantum Internet** *[QI]* — A network of quantum networks, expected to merge with the
  existing (classical) Internet; a hybrid that either improves classical applications or
  enables new quantum ones.

- **Quantum repeater** *[QI]* — The core building block of a quantum network: a node that
  creates long-distance entangled pairs via entanglement swapping (and distillation),
  overcoming the distance limits that no-cloning imposes.

- **Quantum router** *[QI]* — A quantum repeater that additionally runs a control plane,
  participating in network management and deciding which qubits to swap to satisfy end-to-end
  requests.

- **End-node** *[QI]* — A node that hosts user applications (client, server, or peer) and can
  receive and handle an entangled pair, but need not perform swapping and need not have
  quantum memory. Must also interface to the classical Internet for control.

- **Quantum link** *[QI]* — A link that can generate an entangled pair between two directly
  connected repeaters; may include mid-point elements and a dedicated classical channel for
  coordinating entanglement generation.

- **Quantum data plane** *[QI]* — The plane that *processes and swaps entangled pairs* (and,
  in third-generation networks, forwards qubits). Unlike a classical data plane it carries no
  user data — it hands the user the *resources* (Bell pairs) to move their own data via
  teleportation. A quantum node runs this alongside a classical data plane and must correlate
  information between the two, since qubits carry no headers and all control information
  travels on classical channels.

---

## 5. Network generations and development stages

Two orthogonal classification frameworks appear across the literature — keep them distinct.

### Error-management "generations" *(after ["Optimal architectures for long distance quantum communication"](https://doi.org/10.1038/srep20463))*
Defined by the *direction of classical signalling* their protocols require; not a strict
timeline and they do not obsolete one another.

- **First generation** *[QI]* — Heralding for loss tolerance + entanglement distillation for
  error tolerance (bi-directional signalling).
- **Second generation** *[QI]* — Add QEC codes for error tolerance (uni-directional, then
  eventually no signalling via logical Bell pairs); still herald for loss.
- **Third generation** *[QI]* — Directly transmit QEC-encoded qubits to adjacent nodes with
  no classical signalling for loss or error; enable qubit forwarding alongside swapping.

### Six development stages *(after ["Quantum internet: A vision for the road ahead"](https://doi.org/10.1126/science.aam9288))*
Each stage adds functionality and unlocks new applications.

1. **Trusted repeater networks (Stage-1)** — Basic QKD; end-to-end security relies on
   *trusted nodes*.
2. **Prepare-and-measure networks (Stage-2)** — End users can prepare and measure qubits;
   end-to-end secure QKD without trusting intermediates.
3. **Entanglement distribution networks (Stage-3)** — Quantum repeaters + entanglement
   distribution enable long-distance, entanglement-based QKD.
4. **Quantum memory networks (Stage-4)** — Repeaters can store and manipulate entangled
   qubits; enables applications such as blind quantum computing.
5. **Fault-tolerant few-qubit networks (Stage-5)** — Repeaters can perform error correction
   / fault-tolerant computation on received data.
6. **Quantum computing networks (Stage-6)** — Full quantum internet; large-qubit distributed
   quantum computing.

- **Prepare-and-measure** *[QI]* — A class of scenarios where quantum nodes only prepare and
  measure qubits, with no storage or processing; BB84 QKD is the canonical example.

---

## 6. Applications and cross-cutting terms

- **Secure communication setup** *[QI]* — Secure cryptographic key distribution between two
  or more end nodes; the flagship use case, most commonly via QKD.

- **Quantum Key Distribution (QKD)** *[QP]* — A method leveraging quantum mechanics (e.g.
  no-cloning) for two parties to establish the same shared, secret, classical key with
  information-theoretic security. **BB84** is the canonical prepare-and-measure protocol.

- **Distributed quantum computing** *[QI]* — Connecting many small-capacity quantum computers
  to work as one larger virtual quantum computer.

- **Blind quantum computing (BQC)** *[QI]* — A client delegates a computation to one or more
  remote quantum servers without revealing the input data (or, in universal variants, the
  computation itself).

- **Local Operations and Classical Communication (LOCC)** *[QP]* — A model where distributed
  parties proceed in rounds, freely exchanging classical information and performing local
  quantum operations, each round's actions depending on prior results. Underlies
  teleportation and many distributed protocols.
