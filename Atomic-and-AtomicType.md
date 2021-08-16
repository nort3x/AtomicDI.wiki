### Atomic as the basis

`Atomic` is the fundamental building block in this framework<br/>
any `Atomic` that we find will be analyzed during initialization<br/>
any custom annotation you annotate with `Atomic` is also considered `Atomic` as well<br/>


Atomic types also has a `AtomicType` wrapper which can be used to conveniently analyze Atomics in custom Configurations and Rules<br/>
you can access `AtomicType` with `AtomicTupe.of(type)` method 