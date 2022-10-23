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