<p align="center">
   <img src="https://raw.githubusercontent.com/albus-shore/Llyra/main/assets/logo.png" width="240" alt="Llyra Logo"/>
</p>
 
<h1 align="center">Llyra Architecture</h1>
<p align="center"><em>This section introduces the architecture of Llyra.</em></p>
<p align="center"><em>Explains how Llyra is structured, how information flows through the system, and how the framework can be customized or extended.</em></p>

---

## 🪜 Overall
This section provides an overview of the **package structure of `Llyra`** and the **primary design principles** of the system.

These elements are essential for understanding the overall architecture of `Llyra`.

### 📦 Package Structure
``` mermaid
mindmap
    root(Llyra)
        data
        components
        backends
        engines
        exceptions
        utils
```

The `Llyra` package consists of six sub-packages: `data`, `components`, `backends`, `engines`, `exceptions`, and `utils`.

The responsibilities of these sub-packages are summarized below:
  - `data`: Contains all **data classes** used to represent the runtime states of Llyra components.
  - `components`: Contains all **component classes** responsible for Llyra’s internal functionality, excluding direct model inference.
  - `backends`: Contains all **backend classes** that provide model inference capabilities.
  - `engines`: Contains the **`Llyra` engine class**, which coordinates components and backends as a unified system.
  - `exceptions`: Contains all **custom exception classes** defined by Llyra.
  - `utils`: Contains all **internal utility modules** used to support the implementation of Llyra. This sub-package is intended for internal use only and should not be used outside the Llyra package.

### 📜 Design Principles
  1. **Agent-oriented design**: Llyra follows an agent-like design discipline, where **environment configuration** remains **stable** after initialization and **hot-changing inference strategies** is generally **discouraged**.
  2. **Logic and data separation**: Runtime data is stored in **dedicated data classes**, while components focus on **manipulation logic** rather than data ownership.
  3. **Immutable runtime data**: Runtime data is designed to be **immutable**, which requires **new data instances** to be **constructed** whenever updates are needed.
  4. **Unified backend abstraction**: Local and remote backends expose **a unified inference interface** coordinated through engine-level workflows.
  5. **Engine-centered coordination**: Components and runtime data are **coordinated** by the **`Llyra` engine** through high-level system operations.
  6. **Explicit runtime control**: Critical runtime states must be **explicitly specified in code** when required.
  7. **Path-based resource loading**: External resources required by Llyra are **specified by path** rather than embedded directly as content.

---

