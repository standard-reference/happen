---
description: Handlers, flows and errors.
---

# Writing handlers

How the code inside nodes is written, resumed and kept honest:

* [Handlers and lines](handlers-and-lines.md): the composition rule, line policies, and why a handler can be resumed after a crash.
* [Flows](flows.md): returning a function to continue, returning data to finish, and steps chosen at runtime.
* [Errors and parking](errors-and-parking.md): declared errors, origins as error boundaries, and what happens to bugs.
