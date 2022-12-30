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

Ubio <-- DataBuffer: composition
Ubio <-- Callback: composition
Ubio <-- UBlockDevice: composition
Ubio <-- IArrayDevice: composition
Event <|-- Callback : implements
UBlockDevice <|-- UfileSsd: implements

class DataBuffer {
  buffer: Arc_Mutex_Vec_u8
  size: usize
  current_address: u64
}

class Callback {
  <<trait: Send>>
}

class Event {
  <<trait: Send>>
  Execute()
}

class UBlockDevice {
  <<trait: Sync+Send>>
  SubmitAsyncIO()
}

class IArrayDevice {
  <<trait>>
}

class UfileSsd {
  filePath: FilePath
  fileSize: usize,
  file: Arc_Mutex_Option_File
  property: DeviceProperty
}


```
