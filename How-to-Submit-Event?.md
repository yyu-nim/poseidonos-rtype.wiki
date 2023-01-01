## Event 만들고 제출하는 방법 
```rust
let w_event = Box::new(WriteSubmission::new(volumeIo));
spdk_event_scheduler::SendSpdkEvent(Some(w_event));
```
1. 원하는 rust struct를 만든다. `MyStruct`라 하자.
2. `Impl Event for MyStruct` 를 구현한다.
3. 컴파일이 되게 만든다. 이 부분이 어렵겠지만, 결국은 될 것이고 추후 runtime 디버깅을 거의 안하거나 적게 하게 될 것이다.
4. `spdk_event_scheduler::SendSpdkEvent(Some(Box::new(MyStruct{})))`처럼, 방금 구현한 struct 객체를 Some()으로 감싸서 던진다.


## Event path
```mermaid
sequenceDiagram
  participant pos_modules
  participant spdk_event_scheduler.rs
  participant EventFrameworkApi
  participant unvmf_io_handler.rs
  participant FakeReactor
  par general
  pos_modules->>spdk_event_scheduler.rs: SendSpdkEvent(Option<Box<dyn Event>>)
  spdk_event_scheduler.rs->>EventFrameworkApi: SendSpdkEvent(EventClosure)
  EventFrameworkApi->>EventFrameworkApi: eventSingleQueue.push(EventClosure)
  and AIO::SubmitAsyncIO()
  pos_modules->>spdk_event_scheduler.rs: SendSpdkEvent(Option<Box<WriteSubmission>>)
  and AIO::SubmitAsyncIO()
  pos_modules->>spdk_event_scheduler.rs: SendSpdkEvent(Option<Box<ReadSubmission>>)
  end
  loop spdk_event_scheduler::spin_up_completion_reactor
  FakeReactor->>unvmf_io_handler.rs: UNVMfCompleteHandler()
  unvmf_io_handler.rs->>EventFrameworkApi: CompleteSingleQueueEvents()
  EventFrameworkApi->>EventFrameworkApi: event = eventSingleQueue.pop()
  EventFrameworkApi->>EventFrameworkApi: execute "event"
  EventFrameworkApi->>unvmf_io_handler.rs: there are/aren't remaining events
  end
```
* `UNVMfCompleteHandler`
  * 원래는, 아래와 같이 pos의 초기화 시점에 SPDK로 function pointer를 등록해서 reactor가 loop을 돌면서 호출해주도록 해야 하지만, 현재 SPDK 통합이 숙제로 남아있기 때문에, `spin_up_completion_reactor()`라는 일종의 fake reactor loop을 만들어서 test context에서 사용하도록 하였음.
```rust
impl Poseidonos {
  ...
    fn _SetupThreadModel(&self, _conf: &PosConfiguration) {
      SpdkCallerSingleton.SpdkBdevPosRegisterPoller(Some(UNVMfCompleteHandler));
      
  ...
}
```
