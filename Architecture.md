The BoemiOS kernel is being designed to be an Exokernel system, it means the user-space applications has the capability to interact directly with computer's hardware.

![Simple Exokernel archtecture diagram](https://upload.wikimedia.org/wikipedia/commons/f/f2/Exokernel_revised%28english%29.png)

The main goal is impose as less abstractions as we can for application developers at development time, keep the kernel simple and light. BoemiOS kernel has just an small set of functions if compared with Microkernel systems and mainly with Monolithic kernels:
* Multiplex resources;
* Grant the requested resource is available;
* Ensure security protection/permissions (i.e: The requested resource may by accesses by the requester);
* Handle Hardware Interruptions;

### Why does BoemiOS choose this architecture?

Basically because it seems nice and we'd like to study how it work and try to model this by ourselves :)

### POSIX compliance
BoemiOS doesn't intend to be POSIX compliant as it'd need to implement several abstraction layers on kernel side, however there's plans to implement a library which emulates POSIX, at least on its basic aspects. This library layer will be usefull when porting existing applications which relies on POSIX interface to work.

### Next chapters
We're writing this documentation on the fly, so more detailed stuff may be added at any moment.

