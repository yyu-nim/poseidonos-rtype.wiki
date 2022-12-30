```mermaid

classDiagram

class Ubio {
  <<Arc_Mutex>>
  dir: UbioDir
  lba: u64
  arrayId: i32
  arrayName: String
  eventIoType: BackendEvent
  origin: Ubio
}

Ubio <-- DataBuffer: composition
Ubio <-- Callback: composition
Ubio <-- UBlockDevice: composition
Ubio <-- IArrayDevice: composition
Event <|-- Callback : implements
UBlockDevice <|-- UfileSsd: implements
Callback <|-- WaitReadDone: implements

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
  <<trait: Send>>
  GetUblock()
  SetUblock(UBlockDevice)
}

class UfileSsd {
  filePath: FilePath
  fileSize: usize,
  file: Arc_Mutex_Option_File
  property: DeviceProperty
}

class WaitReadDone {
  unparker: Unparker
  done: bool
}


```
