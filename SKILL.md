---
name: python-hot-patch
license: Apache-2.0
description: Hot-patch a running CPython process with the operator's approval when restarting would lose important in-memory state.
---

# Python Hot Patch

Use this skill for a small change to an existing Python object or method when restarting would lose state you need. Use an existing control API, signal handler, or debug endpoint if it can make the change. Restart if you can afford to lose the current state.

## Scope

- Follow the target environment's debugging policy. Get explicit authorization immediately before attaching a debugger or submitting a patch.
- Leave interpreter internals, object layouts, native extension state, model structure, optimizer state, and invariants shared across threads to a restart or a supported control mechanism.
- Run the patch only at a Python safe point. Calling `PyRun_SimpleString` directly from an arbitrary thread stopped in a debugger can deadlock or corrupt the interpreter.

## Workflow

1. Confirm the target PID, CPython version, relevant source, and current value or behavior. Define how you'll check that the process stays healthy and the fix works.
2. Make the patch check the identity and expected state of the object before changing it. Write a fresh completion marker with the old and new values after the change.
3. Confirm which option the environment supports and get approval just before using it. If the appropriate option is unavailable, disabled, or denied, stop and explain why.
   - **CPython 3.14 and later.** Use [`sys.remote_exec`](https://docs.python.org/3.14/library/sys.html#sys.remote_exec) if enabled and permitted. The two interpreters must match in major and minor version. If either is a prerelease, match the exact version. The target's main thread runs the patch later. Keep the file readable at the same path and leave it unchanged while the patch is pending.
   - **Earlier CPython.** Check that the environment permits debugger attachment and exposes the required symbols. Use its approved `gdb` workflow with `Py_AddPendingCall` to schedule the patch at a safe point on the Python main thread. Confirm whether the callback was queued, then detach.
4. Submit the patch once. Both methods are asynchronous, so keep a single submission in flight across both. If you can confirm submission failed, report the failure. Otherwise, wait for the marker or for the process to exit. If you hand off while the outcome is unknown, report it as pending and keep the patch file and other files it still needs.
5. Check the application's behavior, errors, and resource use independently of the completion marker. Once the fix is verified, make the same change in the source or configuration so it survives a restart.

## Async semaphore changes

To raise a concurrency limit backed by `asyncio.Semaphore`, make the change on the event-loop thread. Call `release()` once per added slot on the existing semaphore, then update the stored limit. Keep the original semaphore so tasks already waiting on it can proceed.

If native I/O is keeping the main thread busy, wait until it reaches a Python safe point.

## Handoff

Report the PID and method used, whether the submission was accepted and the marker appeared, and the old and new state. Include the application checks, any source or configuration change, and the files a pending patch still needs.
