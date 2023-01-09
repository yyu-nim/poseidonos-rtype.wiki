## Trait design

1) Callback은 `trait`으로 구현되어 있다. `Event`를 상속받기 때문에, `Send` marker trait을 그대로 물려받게 된다. 쉽게 말하면, Callback을 구현하는 struct는 thread를 옮겨 다니면서 실행될 수 있어야 한다. 이것은, struct 내의 멤버 변수들이 모두 Send 속성을 가져야만 가능할 것이다.
2) Template method pattern이 적용되어 있다. `Execute(), _InvokeCallee(), _RecordCallerCompletionAndCheckOkToCall(), _PreCallExecuteCallee()`는 default implementation 이 있어 따로 override 할 필요가 없다. `_DoSpecificJob()`를 override해서 원하는 business logic을 구현하면 된다.
3) 한가지 특이 사항은, `_TakeCallee(), _MarkExecutedDone()`역시 강제로 override 하여 구현해야 한다는 점이다. 이것은, trait 내에 member 변수를 두지 못하는 RUST 특성 때문인데, 추후 개선의 여지가 있다.

```rust
pub trait Callback : Event {
    fn Execute(&mut self) -> bool { 
        // Default 구현 있음
        ...
    }

    fn _InvokeCallee(&mut self) {
        // Default 구현 있음
        ...
        }
    }

    fn _RecordCallerCompletionAndCheckOkToCall(&self) -> bool {
        // Default 구현 있음
        ...
    }
    fn _PreCallExecuteCallee(&self) {
        // Default 구현 있음
        ...
    }

    fn _DoSpecificJob(&mut self) -> bool; // Default 구현 없음. 개발자가 직접 business logic을 구현해야 할 부분. C++에서의 "pure virtual" function.

    // 아래 두개는, trait이 member variable을 못가지기 때문에, member getter/setter를
    // pure function으로 두어 개발자에게 맡기도록 함; abstract struct 같은게 있었으면 좋을듯;
    fn _TakeCallee(&mut self) -> Option<Box<dyn Callback>>;
    fn _MarkExecutedDone(&mut self);
}

```

## Known Limitations

* Callee를 가지지 못한다.

* C++/Java가 가지는 polymorphism 지원이 미흡하다. 따라서, 개발자가 parent/child 가 가진 동일 signature의 method 중 어느 쪽을 호출할지를 명시적으로 지정해주어야 한다. 예를 들어, `Callback`과 `Event`가 모두 `Execute()`라는 method를 가지고 있을 때, Event를 상속받는 Callback을 구현한 struct A가 Callback이 가진 Execute()를 호출하고 싶다면, 명시적으로 `Callback::Execute()` 를 해주어야 한다.
```rust
pub trait Event {
  fn Execute(&mut self) -> bool;
}
pub trait Callback : Event {
  fn Execute(&mut self) -> bool;
}
impl Event for Ubio { ... }
impl Callback for Ubio { ... }
pub struct Ubio {
  pub callback: Option<Box<dyn Callback>>,
}
...
if bio.callback.is_some() {
  let callback_closure = bio.callback.as_deref_mut().unwrap();
  Callback::Execute(callback_closure);
}
```

* 그 밖에 또 있을지도...