## 1번 디자인
UBlockDevice 마다 thread (혹은 actor)를 만들어서, Caller는 (예를 들면 IODispatcher)는 UBlockDevice의 tx를 통해 커맨드를 보내고, UBlockDevice은 rx로 받은 커맨드를 처리.

```mermaid
flowchart LR
    caller1 --> |UBlockCommand|UBlockA
    caller1 --> UBlockB
    caller1 --> UBlockC
    caller2 --> UBlockA
    caller2 --> UBlockB
    caller2 --> UBlockC
    caller1[Caller1\n- tx.A\n- tx.B\n- tx.C]
    caller2[Caller2\n- tx.A\n- tx.B\n- tx.C]
    UBlockA[UBlockA\n- rx]
    UBlockB[UBlockB\n- rx]
    UBlockC[UBlockC\n- rx]
```

```rust
enum UBlockCommand {
  Open,
  Close,
  SubmitAsyncIO,
  CompleteIOs,
  ...
}
```

이 경우 callback등은 누가 처리하는지 이것도 별도의 thread가 되어야 하는지 등이 추가 고려되어야 함.

## 2번 디자인
UBlockDevice 객체를 Arc<Mutex<>>로 감싸서, 이를 필요로 하는 struct의 member 에 Arc::clone()으로 소유권을 공유하는 방식. pos-cpp의 현재 구조를 그대로 따를 수 있음.
```mermaid
classDiagram
  class Caller1 {
    UBlockA: Arc_Mutex_UBlockDevice
    UBlockB: Arc_Mutex_UBlockDevice
    UBlockC: Arc_Mutex_UBlockDevice
  }
  class Caller2 {
    UBlockA: Arc_Mutex_UBlockDevice
    UBlockB: Arc_Mutex_UBlockDevice
    UBlockC: Arc_Mutex_UBlockDevice
  }
  class UBlockDevice {
    fn Open()
    fn Close()
    fn SubmitAsyncIO()
    fn CompleteIOs()
    ..
  }
Caller1 *-- UBlockDevice: has
Caller2 *-- UBlockDevice: has
```

## Design Decision
2번안으로 한다. UBlockDevice의 atomic reference를 share하는 방식으로 multiple owner를 가질 수 있도록 하고, 이것은 현재 pos-cpp의 `using UblockSharedPtr = std::shared_ptr<UBlockDevice>;` 를 사용하는 방식과 유사하기 때문에 pos-cpp -> pos-rtyp의 line by line 포팅의 난이도를 낮춰줄 것이라는 판단이다. 기본적인 기능이 검증되고 나면, 1번안으로 리팩토링 하여 parallelism&concurrency를 극대화하고 modular architecture를 가져갈 수 있을 것이다.
