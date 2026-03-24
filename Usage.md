<p align="center">
   <img src="https://raw.githubusercontent.com/albus-shore/Llyra/main/assets/logo.png" width="240" alt="Llyra Logo"/>
</p>
 
<h1 align="center">Llyra Usage</h1>
<p align="center"><em>This section explains how to use Llyra in practice.</em></p>
<p align="center"><em>It covers basic inference workflows, common calling patterns, and flexible runtime operations.</em></p>

---

## 🖨️ How to Perform Inference
This section provides **workflows**, **step-by-step instructions**, and **demos** for performing inference with `Llyra`.
### 🛝 Inference Workflows
#### Initial Inference Workflow
``` mermaid
graph TD
Start(Start) --> Build.File.Config[Prepare config.toml]
Build.File.Config --> Build.File.Strategy[Prepare strategy.toml]
Build.File.Strategy -.-> |Optional| Build.File.Prompt[Prepare prompt.txt]
Build.File.Strategy --> Build.Llyra[Create `Llyra` instance]
Build.File.Prompt -.-> Build.Llyra
Build.Llyra -.-> |Optional| Change.Llyra.Path[Set config path]
Build.Llyra --> Initialize.Llyra[Initialize Llyra]
Change.Llyra.Path -.-> Initialize.Llyra
Initialize.Llyra -.-> |Optional and Not Recommended| Change.Llyra.Strategy[Update strategy]
Initialize.Llyra --> Build.Llyra.Section[Create new section]
Change.Llyra.Strategy -.-> Build.Llyra.Section
Build.Llyra.Section --> Llyra.Inference[Run inference]
Llyra.Inference --> End(End)
```
#### Continued Inference Workflow
``` mermaid
graph TD
Start(Start) --> Llyra.Inference[Run inference]
Llyra.Inference --> End(End)
```
> _🚨 **Caution:** Continued inference is only available in `chat` mode. An exception will be raised in `call` mode._
#### New Section Inference Workflow
``` mermaid
graph TD
Start(Start) --> Build.Llyra.Section[Create new section]
Start -.-> |Optional and Not Recommended| Change.Llyra.Strategy[Update strategy]
Change.Llyra.Strategy -.-> Build.Llyra.Section
Build.Llyra.Section --> Llyra.Inference[Run inference]
Llyra.Inference --> End(End)
```
> _🚨 **Caution:** Inference strategies can be updated during runtime, but such changes do not rewrite the strategies recorded in existing logs. In practice, updating strategies only before creating a new section is recommended._
#### Retrieved Section Inference Workflow
``` mermaid
graph TD
Start(Start) --> Retrieve.Llyra.Section[Retrieve logged section]
Retrieve.Llyra.Section --> Llyra.Inference[Run inference]
Llyra.Inference --> End(End)
```
> _💡 **Note:** Retrieving a logged section also prepares the corresponding runtime state for subsequent inference, but no new inference is performed until `infer` is explicitly called._