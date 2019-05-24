# Rationale
This RFC discuss the possiblity to implement remote procedure calls using 
the ptrace interface. The most common scenario we need do RPC is when a
tracee is stopped by some ptrace event, because the tracee is in stopped
state, it should be possible for the tracer to inject function calls, for
instance, in GDB, we can call the inferior's regular functions by *call*
command.

To clarify, In most cases, rpc is started by the tracer, calling 
functions inside the tracee. if a tracee need to call functions from
the tracer, the tracer should choose a more general RPC such as *tarpc*,
or *capnp*, and it can be done by abusing `LD_PRELOAD` which we've being
using.

There're several things worth mentioning how a ptrace rpc should be
implemented.

# Remote call API
The proposed api would be something like:

```rust
  fn rpc_call(func: u64, args: [u64; 6]) -> i64
```

# resolving symbol/function address
Since the symbols are from trace's address space, the tracer need to do
proper symbol resolving, this should be easy when tracer caught the ptrace
exec event, or when applying `LD_PRELOAD`.

There're limitations, such that the function should be C like functions,
who does not depends on objects (i.e.: c++ class non-static functions). if
we can mangle function names in runtime, it would also make things easier,
otherwise we'd have to hardcode demanged names, or call unmangled functions
only (such as C functions). Since rust does not have a stable ABI (i.e.: how
 could we decode fat pointers or borrow call conventions) , we could
just stick with C function calls only.

# Arguments passing
After we know the function address we're calling, we also need to pass
arguments to the very function. The most straight forward way is to push
the arguments passed from the tracer onto tracee's stack, by using
`ptrace::poke`, however, it wouldn't work well when some arguments passed 
are actually pointers: unless there're legal pointer to the tracee's point
of view. Adjust stack pointer for additional space (to hold data for 
pointers) wouldn't be ideal, because the stack allocation would totally
depends on how pointed data are allocated (on tracee's stack). A better and
easier approach would be allocate pages in the tracee, by injecting `mmap`
syscalls, which (injecting syscalls) is a lot easier. The allocation can be
avoid, if they're pre-allocated during thread startup, such as `execvpe`, 
`fork`, `vfork`, or `clone`. but they must be local to the threads, because
the tracer can run multiple threads even in the same process group.

# Save/restore scratch registers
After we inject rpc calls, the register state to the tracee should be like 
the injected function calls never happened. Which means the tracer have to
save scratch (or caller-saved) registers, as well as *sse*/*avx* registers.

The general purpose caller-saved registers are:

```
rax, rdi, rsi, rdx, rcx, r8, r9, r10, r11
```

While the *sse*/*avx* registers can be saved by `xsave/xrstor`. However, the
*xsave* area can be as large as 2048bytes (AVX-512), so it may not be 
safe to assume we can simply adjust tracee's stack pointer; an better
solution would be switch stack pointers when doing rpc calls, which we'll
be focus on. After the rpc is done, we pop the saved registers, and switch
back to the original stack pointer. We can re-use the allocated memory for 
rpc next time, if not freed.

# *x86_64* call convention
The full *x86_64* call convention is quite complex, full details can be found in
the *x86_64* [psABI](https://github.com/hjl-tools/x86-psABI/wiki/X86-psABI). It is
quite complex to support the full call conventions, such as when passing structures
by value, floating points, etc. For simplicity, we only supports passing up to 
six arguments and assume all of them have a *INTEGER* type.

# return to the tracer
Another challange is how would the rpc return, remember the tracee is in stopped
state, the tracee must be resumed to do the actual rpc, we can either:

## set return address to a breakpoint (`0xcc`) instruction

We can resume, after the rpc finished, the `retq` instruction will hit the 
breakpoint, so that the tracer can redirect control back to the original 
state. This is like a synchronous rpc, we can also get return value back by
inspecting `rax` register.

## set return address to original `rip` of ptrace stops

We do not resume, the resume happens later by some ptrace state machine. after
rpc finished, the `retq` instruction will hit the original `rip` and continue
like nothing happened, because we also save/restore scratch registers. In this
case we don't get return value from `rax`, because there's no extra stops.
However, it is possible to move the return value to some memory location. This
way it more or less like `futures` used commonly in rust, the rpc thus is
asynchronous.

