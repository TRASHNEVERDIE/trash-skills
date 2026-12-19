---
name: printer-spooler-queue-clearing
description: Clear stuck print jobs and restart the spooler without losing drivers or settings.
---

# Printer Spooler Queue Clearing

A single corrupt job can block a printer for days. Clear the queue in order, then find why it stuck.

## When to use

- Jobs sit in queue forever
- Printer shows offline with jobs pending
- Cancelling does nothing
- Same document jams the queue repeatedly

## Workflow

1. **Check the printer itself.**
   Paper, toner, error lights and network connection before touching the PC.
2. **Cancel all jobs.**
   Try normal cancellation and give it a minute to clear.
3. **Stop the spooler service.**
   Stop Print Spooler so locked job files can be removed.
4. **Clear spool folder.**
   Delete queued job files from the spool directory while service is stopped.
5. **Restart the spooler.**
   Start the service and confirm the queue is empty.
6. **Print a test page.**
   Use the printer's own test, then a simple document from the PC.
7. **Hunt the corrupt job.**
   Reprint the suspect document last; a repeat jam means recreate that file.
8. **Update or reinstall driver.**
   Persistent spooler crashes justify a clean driver from the maker.

## Quality checks

- [ ] Queue empty and test page prints
- [ ] Suspect document identified or cleared
- [ ] Spooler service running normally
- [ ] Driver version recorded after any reinstall

## Pitfalls

- Deleting drivers before clearing the queue
- Killing spooler files while service runs
- Reprinting the corrupt job first
- Ignoring printer-side error lights
