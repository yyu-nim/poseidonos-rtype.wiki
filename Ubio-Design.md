```mermaid

classDiagram
  class Ubio
  Ubio: dir UbioDir
  Ubio: lba u64
  Ubio: arrayId i32
  Ubio: arrayName String
  Ubio: eventIoType BackendEvent

Ubio <-- DataBuffer
Ubio <-- trait_Callback
Ubio <-- Arc_Mutex_Ubio



```
- 모든 화살표는 association.
