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
...
