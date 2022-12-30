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

* Ubio
  * Arc<Mutex<Ubio>> 로 Send + Sync 로 만들어서 사용하도록 한다.
    * 여기서 Arc를 쓰는 주 이유는, Ubio의 owner를 여럿 두기 위해서이다. 현재 pos-cpp의 구현상 동일 Ubio의 주소가 origin, split, volume io 등의 여러 구조체에 중복되어 저장되기 때문에, line-by-line rust 포팅을 쉽게 하기 위해서는 비슷한 semantics을 유지하는 것이 좋겠다 판단하였고, 따라서 Arc::clone() 으로 reference를 복사해서 쓰도록 한다. 
    * Arc를 통해 다른 thread로 `Send`를 할 수 있게 되는데, 이는 `Ubio`가 `UNVMfSubmitHandler()`에서 생성되어 `UNVMfCompleteHandler()`에서 완료되어야 하는 POS 구조에도 적합해 보인다.
    * Mutex를 통해 `Sync` 속성을 가지게 되므로 Ubio 내부의 member 들에 대한 race condition을 막을 수 있을 것이다. 동일 Ubio가 동시에 여러 thread에서 사용될 가능성은 낮아보이므로, lock contention은 (거의) 없을 것이라 생각하고, 따라서 획득 오버헤드는 그리 크지 않아야 한다.
  * 위 다이어그램에는 표현되지 않았지만, `Option<T>` 타입으로 정의된 member들은, pos-cpp 구현에서 Ubio의 생성시점에 초기화되지 않고 추후에 lazy init 되는 변수들을 모사하기 위한 것이다. pos-rtype의 기본 구현이 완료되면, RAII 의 원칙으로 리팩토링 할 수 있을 것으로 기대할 수 있다.

* UfileSsd
  * `UBlockDevice`가 Sync를 요구하므로, UfileSsd도 mutable access를 요하는 `file`을 Mutex로 보호하여 concurrent access로 인한 race condition 가능성을 차단한다. 현재는 UfileSsd가 I/O를 synchronous 하게 처리하지만, 추후 channel/actor 기반의 리팩토링을 하게 되면, concurrent async submit 기능이 구현될 수 있을 것이다.
  * `UBlockDevice`가 Send를 요구하는데, 현재 pos-cpp에서는 `UBlockDevice`를 shared_ptr로 여러 owner를 두고 있는 구조이기 때문에, 비슷한 semantics을 유지하기 위해 Arc::clone() 을 써서 reference를 값싸게 복제해서 쓰도록 한다.