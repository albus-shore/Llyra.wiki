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

## 🎛️ Engine
This section provides an overview of the **structure of the `engines` sub-package**, the **public and internal interfaces it defines**, the **coordination workflows through which the engine drives Llyra’s capabilities**, and the **design principles** of this sub-package.

It explains how the `engines` sub-package is organized, what it exposes and what it keeps internal, how the `Llyra` engine and its helper classes are structured, and how this sub-package serves as the coordination layer of the entire system.

### 📦 Public and Internal Module Structure
``` mermaid
graph RL
definition.py --> |Exported| engines
    subgraph definition.py
        Llyra(Llyra)
    end
engines -.- |Internal Only| utils
    subgraph utils
        subgraph classes.py
            Component(Component)
            Data(Data)
        end
    end
    utils --> |Import| definition.py
```
The `engines` sub-package consists of a `definition` module and a `utils` sub-package containing a `classes` module.

The responsibilities of these modules and sub-packages are summarized below:
  - `definition`: Defines the `Llyra` class.
  - `utils`: Contains **internal** utilities used to support the definition and coordination logic of the `Llyra` class.
    - `classes`: Contains helper data classes used to organize the **arguments** of the `Llyra` class more clearly.

### 📓 Module Details
This sub-section describes the **implementation details** and **roles** of the classes defined in the `engines` sub-package.

#### 🕹️ Main Coordinator Class
``` mermaid
classDiagram 
    %% Classes
    class Llyra {
        %% Args
        +component: Component
        +data: Data | None
        +backend: Local | Remote | None
        %% Methods
        -__init__()
        +initialize()
        +new_section()
        +retrieve_section()
        +infer()
        +set_config()
        +update_call()
        +update_chat()
        }
    class Component {
        <<immutable>>
        }
    class Data {
        }
    class Input {
        <<immutable>>
        }
    class Output {
        <<immutable>>
        }
    class backends {
        <<conceptual>>
        }
    %% Relations
    Llyra *-- Component: Initialize / Execute
    Llyra *-- Data
    Llyra *-- backends: Initialize / Execute
    Llyra ..> Input: Build
    Llyra ..> Output: Read
```
> _**💡Note:** The `backends` class shown here is a conceptual abstraction representing the backend layer. In practice, the `backend` argument accepts a concrete instance of either `Local` or `Remote` backends._

The `Llyra` class exposes three _arguments_, one _constructor method_, and seven _public methods_. Interaction with the `Llyra` engine is intended to be performed through its _public methods_.

The responsibilities of these _arguments_, _constructor method_, and _public methods_ are summarized below:
  - **arguments**:
    - `component`: A `Component` instance contains all components required for `Llyra` operations.
    - `data`: A `Data` instance contains all runtime data required for `Llyra` operations, or `None` when no runtime data has been produced.
    - `backend`: A `Local` or `Remote` instance for inference execution, or `None` when no inference backend has been initialized.
  - **methods**:
    - `initialize()`: Performs operations for external file loading, primary runtime data building, and conditional backend initialization.
    - `new_section()`: Performs operations for new inference runtime data building and updating.
    - `retrieve_section()`: Performs operations for internal runtime data reconstruction based on previously recorded log data.
    - `infer()`: Performs operations for interface runtime data building, inference execution, and internal runtime data updating.
    - `set_config()`: Performs operations for default config file path changing.
    - `update_call()`: Performs operations for _call_ strategies updating.
    - `update_chat()`: Performs operations for _chat_ strategies updating.
  - **constructor methods**:
    - `__init__()`: Performs operations for internal components initialization.

#### 🧰 Helper Dataclasses
``` mermaid
classDiagram
    %% Classes
    class Component {
        <<immutable>>
        %% Args
        +config: Config
        +strategy: Strategy
        +prompt: Prompt
        +log: Log
        }
    class Config {
        }
    class Strategy {

        }
    class Prompt {

        }
    class Log {

        }
    class Data {
        %% Args
        +config: ConfigData
        +strategy: StrategyData
        +prompt: PromptData | None
        +log: LogData
        }
    class ConfigData {
        <<immutable>>
        }
    class StrategyData {
        <<immutable>>
        }
    class PromptData {
        <<immutable>>
        }
    class LogData {
        <<immutable>>
        }
    %% Relations
    Component *-- Config
    Component *-- Strategy
    Component *-- Prompt
    Component *-- Log
    Data *-- ConfigData
    Data *-- StrategyData
    Data *-- PromptData
    Data *-- LogData
```

The `Component` dataclass exposes four **immutable** _arguments_, while the `Data` dataclass exposes four _arguments_.

The responsibilities of these _dataclasses_ and their _arguments_ are summarized below:
  - `Component`: Represents the abstraction of components used by the `Llyra` engine.
    - `config`: The `Config` component.
    - `strategy`: The `Strategy` component.
    - `prompt`: The `Prompt` component.
    - `log`: The `Log` component.
  - `Data`: Represents the abstraction of the runtime data produced by `Llyra` components.
    - `config`: Runtime data produced by `Config` component.
    - `strategy`: Runtime data produced by `Strategy` component.
    - `prompt`: Runtime data produced by `Prompt` component.
    - `log`: Runtime data produced by `Log` component.

### 📡 Coordination Workflows
This sub-section illustrates how different parts of the **Llyra system** respond and interact when specific capabilities are invoked.

#### 🏗️ Instance Creation Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Config[Config]
            Strategy[Strategy]
            Prompt[Prompt]
            Log[Log]
        end
    end
    %% Operations
    User ==> |Create| Llyra
    Llyra ==> |Initialize| Config
    Llyra ==> |Initialize| Strategy
    Llyra ==> |Initialize| Prompt
    Llyra ==> |Initialize| Log
```

#### ▶️ Instance Initialization Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Files
        File.config((config.toml))
        File.strategy((strategy.toml))
        File.prompt((prompt.txt))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Config[Config]
            Strategy[Strategy]
            Log[Log]
        end
        subgraph Data
            ConfigData(ConfigData)
            StrategyData(StrategyData)
            LogData(LogData)
        end
        subgraph backends
            Local[Local]
            Remote[Remote]
        end
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra ==> |Execute| Config
    File.config --> |Load| Config
    Config --> |Build| ConfigData
    Llyra ==> |Execute| Strategy
    ConfigData --> |Read| Strategy
    File.strategy --> |Load| Strategy
    File.prompt -.-> |Load| Strategy
    Strategy --> |Build| StrategyData
    Llyra ==> |Execute| Log
    Log --> |Build| LogData
    Llyra -.-> |Initialize when `mode == local`| Local
    linkStyle 11 stroke-width:4px
    Llyra -.-> |Initialize when `mode == remote`| Remote
    linkStyle 12 stroke-width:4px
```

#### 📂 Section Creation Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Prompt[Prompt]
            Log[Log]
        end
        subgraph Data
            ConfigData(ConfigData)
            StrategyData(StrategyData)
            PromptData(PromptData)
            LogData(LogData)
        end
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra ==> |Execute| Prompt
    Prompt --> |Build| PromptData
    Llyra ==> |Execute| Log
    LogData --> |Read| Log
    ConfigData --> |Read| Log
    StrategyData --> |Read| Log
    Log --> |Update| LogData
```

#### 🗃️ Section Retrieval Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Strategy[Strategy]
            Prompt[Prompt]
            Log[Log]
        end
        subgraph Data
            StrategyData(StrategyData)
            PromptData(PromptData)
            LogData(LogData)
        end
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra ==> |Execute| Log
    LogData --> |Read| Log
    Log --> |Update| LogData
    Llyra ==> |Execute| Strategy
    LogData --> |Read| Strategy
    StrategyData --> |Read| Strategy
    Strategy --> |Update| StrategyData
    Llyra ==> |Execute| Prompt
    LogData --> |Read| Prompt
    Prompt --> |Build| PromptData
```

#### 🖥️ Inference Local Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Prompt[Prompt]
            Log(Log)
        end
        subgraph Data
            ConfigData(ConfigData)
            StrategyData(StrategyData)
            PromptData(PromptData)
            LogData(LogData)
        end
        subgraph backends
            Local[Local]
        end
        Input(Input)
        Output(Output)
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra --> |Build| Input
    Llyra ==> |Execute before| Prompt
    PromptData --> |Read before| Prompt
    Input --> |Read| Prompt
    Prompt --> |Update before| PromptData
    Llyra ==> |Execute| backends
    ConfigData --> |Read| Local
    StrategyData --> |Read| Local
    PromptData --> |Read| Local
    LogData --> |Read| Local
    Local --> |Build| Output
    Llyra ==> |Execute after| Prompt
    PromptData --> |Read after| Prompt
    Output --> |Read| Prompt
    Prompt --> |Update after| PromptData
    Llyra ==> |Execute| Log
    LogData --> |Read| Log
    Input --> |Read| Log
    Output --> |Read| Log
    Log --> |Update| LogData
    Output --> |Read| Llyra
    Llyra --> |Return| User
```

#### 📩 Inference Remote Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
    User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Prompt[Prompt]
            Log(Log)
        end
        subgraph Data
            ConfigData(ConfigData)
            StrategyData(StrategyData)
            PromptData(PromptData)
            LogData(LogData)
        end
        subgraph backends
            Remote[Remote]
        end
        Input(Input)
        Output(Output)
    end
    subgraph Remote Server
        Service[Service]
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra --> |Build| Input
    Llyra ==> |Execute before| Prompt
    PromptData --> |Read before| Prompt
    Input --> |Read| Prompt
    Prompt --> |Update before| PromptData
    Llyra ==> |Execute| backends
    ConfigData --> |Read| Remote
    StrategyData --> |Read| Remote
    PromptData --> |Read| Remote
    LogData --> |Read| Remote
    Remote --> |Request| Service
    Service --> |Respond| Remote
    Remote --> |Build| Output
    Llyra ==> |Execute after| Prompt
    PromptData --> |Read after| Prompt
    Output --> |Read| Prompt
    Prompt --> |Update after| PromptData
    Llyra ==> |Execute| Log
    LogData --> |Read| Log
    Input --> |Read| Log
    Output --> |Read| Log
    Log --> |Update| LogData
    Output --> |Read| Llyra
    Llyra --> |Return| User
```

#### ⚙️ Config Path Update Workflow 
``` mermaid
graph TD
    %% Layers
    subgraph Users
        User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Config[Config]
        end
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra ==> |Execute| Config
```
#### 🧮 Strategy Update Workflow
``` mermaid
graph TD
    %% Layers
    subgraph Users
        User((User))
    end
    subgraph Llyra System
        Llyra[Llyra]
        subgraph Component
            Strategy[Strategy]
        end
        subgraph Data
            StrategyData[StrategyData]
        end
    end
    %% Operations
    User ==> |Call| Llyra
    Llyra ==> |Execute| Strategy
    StrategyData --> |Read| Strategy
    Strategy --> |Update| StrategyData
```

### 🔤 Action Semantics
The section uses a consistent set of action labels to describe different layers of system behavior.

These labels are not arbitrary; they represent distinct semantic roles within the Llyra execution model.

#### 🧑‍💻 User Interaction
- `create`: Create a new `Llyra` instance
- `call`: Invoke a method on the `Llyra` engine
- `return`: Return results from `Llyra` to the user

#### ⚙️ Engine Execution
- `execute`: The `Llyra` engine invokes a component or backend to perform an operation
- `initialize`: Create and initialize component or backend instances

#### 🧬 Data Flow
- `load`: Load external resources into the system (e.g., configuration files)
- `read`: Access existing runtime data
- `build`: Create new runtime data without dependency on existing data
- `update`: Create new runtime data derived from existing runtime data

### 📜 Design Principles
  1. **Deterministic orchestration**: 
    The `Llyra` engine does not branch its execution flow based on runtime data. 
    All variability in behavior is handled by components.

  2. **Coordination-only execution**: 
    The `Llyra` engine acts purely as a coordination layer.  
    It invokes component methods, injects required arguments, and preserves their return values, without interpreting or modifying component logic.

  3. **Layered data lifecycle**: 
    Runtime data is strictly layered:
      - Persistent data is stored and managed by the engine.
      - Ephemeral interface data exists only within the scope of specific method calls. Cross-method state must always rely on persistent runtime data.

  4. **Method-driven state management**: 
    Although arguments of the `Llyra` engine are public, they are not intended to be modified manually.
    All state transitions must be performed through engine methods to ensure consistency and integrity.

  5. **Aggregation over fragmentation**: 
    The `Llyra` engine depends on aggregated abstractions rather than directly referencing fragmented lower-level implementations.
    This enforces a clean boundary between coordination logic and implementation details.

  6. **Pluggable but uniform backends**:
    Backend implementations are designed to be interchangeable.
    The engine interacts with them through a unified interface, without requiring knowledge of their internal differences.
