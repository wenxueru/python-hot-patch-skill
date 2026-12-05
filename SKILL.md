---
name: python-hot-patch
license: Apache-2.0
description: Apply narrow, verifiable hot patches to an authorized running CPython process when a restart would lose valuable in-memory state.
---

# Python Hot Patch

Use this only when restarting would lose valuable in-memory state and the requested change can be expressed as a small mutation of existing Python objects or methods.

## Safety boundary

- Obtain explicit authorization immediately before submitting a patch or attaching a debugger. Follow the target's debugging policy.
- Prefer restart, a supported control API, signal handler, or existing debug endpoint when available.
- Do not hot-patch interpreter internals, object layouts, native extension state, model structure, optimizer state, or invariants spanning multiple threads.
- Never call `PyRun_SimpleString` directly from an arbitrary stopped thread. It may not own the GIL and can deadlock or corrupt the interpreter.
- Apply once. A fresh completion marker records the old and new values after the change.

## Workflow

1. Identify the exact PID, CPython version, relevant source, and live state. Define acceptance checks for process survival and the expected application behavior.
2. Prepare a narrow patch that checks the target object's identity and expected old state before applying the change.
3. Check which path is supported and obtain authorization immediately before submission. Report a blocker if the appropriate path is unavailable, disabled, or denied.
   - **CPython 3.14+.** Use [`sys.remote_exec`](https://docs.python.org/3.14/library/sys.html#sys.remote_exec) when enabled and permitted. Match major and minor versions, or the exact version if either interpreter is a prerelease. The patch runs later on the target's main thread. Keep the patch file readable at the same path and unchanged while it is pending.
   - **Earlier CPython.** Check `ptrace`/seccomp policy, debugger availability, and exported symbols. Use gdb briefly to schedule the patch through the temporary `Py_AddPendingCall` bridge, then detach. Check whether the queue accepted the callback. The callback calls `PyRun_SimpleString` on the Python main thread at an interpreter safe point.
4. Report a confirmed submission failure. For accepted or uncertain submissions, wait for the marker or process exit. If the result stays unknown, report it as pending and preserve files needed for execution. Keep a single submission in flight across both paths.
5. Verify the outcome independently by checking application behavior, errors, and resource usage. After verification, persist the equivalent source or configuration fix.

## Async semaphore changes

For an `asyncio.Semaphore` concurrency increase, run the mutation on the event-loop thread. If the old limit is `old` and the target is `new`, call `release()` exactly `new - old` times and update the owning limit field. Do not replace the semaphore: existing waiters are attached to the original object.

If the callback does not run promptly because the main thread is blocked in native I/O, wait for a natural Python safe point. Do not force arbitrary Python execution through gdb merely to wake it.

## Handoff

Report the PID, execution path, submission and marker status, old and new state, application checks, persisted change, and any temporary files still needed by a pending patch.
