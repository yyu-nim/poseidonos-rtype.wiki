```mermaid

classDiagram
  class Ubio
  <<Arc_Mutex>> Ubio
  Ubio: dir UbioDir
  Ubio: lba u64
  Ubio: arrayId i32
  Ubio: arrayName String
  Ubio: eventIoType BackendEvent
  Ubio: origin Ubio

Ubio <-- DataBuffer
Ubio <-- Callback
Ubio <-- UBlockDevice
Ubio <-- IArrayDevice
Event <|-- Callback : implements

class DataBuffer {
  buffer: Arc_Mutex_Vec_u8
  size: usize
  current_address: u64
}

class Callback {
  <<trait>>
  Execute()
}

class UBlockDevice {
  <<trait>>
}

class IArrayDevice {
  <<trait>>
}



```
- 모든 화살표는 association.
