# Requirements

Mobile devices generally have different operating conditions compared to general purpose machines:

![Mobile device differences](./images/mobile-differences.png)

Each of these differences needs to be considered by the device's operating system:
- A small battery and worse heat dissipation means the OS has to sleep as much as possible
- Lack of swap space means cached apps get killed
- Responsiveness is a priority: the foreground app gets much more resources and apps have a stricter lifecycle
- Apps need to be trusted, so they get sandboxed, are required to be signed, and must prompt for permissions

## Energy

Mobile OSes try to spend as much time sleeping as possbile to maximize battery life.

Furthermore, only the OS can decide when background processes can run.

## Memory

Since mobile devices can only have flash storage, swapping cold pages from RAM to storage would quickly wear out the flash, so swapping is not possbile on mobile.

Mobile OSes instead take a different approach: clean pages are dropped, since they can be re-read later; dirty pages are compressed inside RAM; and background apps are killed much more liberally to free up space.

All of these actions must be transparent to the user.

## Responsiveness

On a screen with a 60Hz refresh rate, each frame has a budget of 16.7 ms to be able to saturate the screen.

To maximize responsiveness, the app that the user is looking at must be the main priority, to be able to give it as much of the limited CPU time as possible. Other apps can be slowed down or killed by the OS.

## Trust

Mobile phones often store confidential and/or personal information. Thus apps have a much higher standard of trust.

To guarantee safety, every app is assumed to be hostile, and is sanboxed *by default*.

# Mobile OS organization

Mobile OSes are structured in 4 layers:
1. Kernel
    Manages processes, memory... just like on desktop
2. System services
    Background processes that supervise apps: they handle permissions, starting and stopping etc.
3. API
    Programming interface that applications use to interact with the device; analogous to system calls
4. Apps
    Processes

Android and iOS both implement these layers, but in different ways.

![Different implementations of the layers](./images/android-ios-stack.png)

# Android

![Android layers](./images/android-layers.png)

## Kernel

Android uses a modified Linux kernel, which works the same way we have already seen, but with some additions.

### The Binder

The *Binder* is a system that allows apps to communicate with each other more easily than what Linux natively allows.

This is needed since only system services can provide information such as GPS, and allows these accesses through what looks like standard method calls, while also fingerprinting each request.

When an app requests an information from a system service, the steps are:
1. The app calls a *proxy object* that looks like it's local to the process
2. The proxy sends a message to the kernel, which then copies the message into the requested service's process
3. The kernel also adds the app's user and process IDs (so these cannot be faked), used by the service to decide whether to fulfill the request or not.

![Binder steps](./images/binder-steps.png)

## Android Runtime

Android apps are written in Java or Kotlin, so they need to run inside a JVM.

The *Android Runtime* (ART) is what runs Android apps.

The advantage of using a virtual machine is better sandboxing: each app runs inside its own ART instance, which can also do extra checks (such as bounds checking) to guarantee a higher degree of safety.

The downside is that ART bytecode needs to be compiled into ARM/x86 instructions before executing. Though this can be offset by using either *just in time* (JIT) or *ahead of time* (AOT) compilation, at the cost of energy.

![JIT/AOT usage](./images/art-tricks.png)

## API

Every app can only interact wit permissions, windows, etc. through the Android API. Apps call the API via the Binder, and all requests are handled inside a single privileged process, `system_server`.

To avoid having to load the entire API framework every time an app runs, it is only loaded once at boot, in a process known as *Zygote*, which then is forked every time an app starts. This way the framework pages can be shared in RAM as copy-on-write, avoiding the overhead of re-initializing them.

# iOS

![iOS layers](./images/ios-layers.png)

On iOS, the framework is Cocoa. The kernel is a hybrid between a BSD and Unix kernel.

## XNU

The iOS kernel is *XNU* ("X is not Unix"). It is made up of 3 parts:
- Mach
    Microkernel, handles threads, scheduling, virtual memory, inter-process communication
- BSD
    Unix interface/system calls (processes, files, signals, users...)
- I/O Kit
    Framework for device drivers

These parts all run in kernel mode as a single program.

## Inter-process communication

On iOS, processes communicate via *Mach ports*: there are different ports and processes can only send a message in a port if it has a send right, given by the kernel, for that port. Analogous to Android's Binder.

![Differences](./images/android-vs-ios-kernels.png)

## No runtime

iOS apps compile to native code, so there is no need for a virtual machine.

While the ART uses a garbage collector, iOS apps use reference counting, handled by the compiler, to manage memory.

## Shared library cache

Instead of forking a process that already loaded the framework code, iOS pre-links all system libraries into a single file, the *dyld shared cache*. Then the dynamic linker `dyld` maps this file into every process' memory as read-only.

# App lifecycle

Contrary to general-purpose OSes, on mobile it is the OS that controls an app's state; the apps only react.

## App states

An app cycles between 4 states:
1. Foreground
    The app that is on screen
2. Background
    Once the user leaves, the app still runs in the background for a short time
3. Suspended
    After the background time is up, the app stays in RAM but gets no CPU time
4. Terminated
    If memory starts to run out, suspended apps get deallocated

![App lifecycle](./images/app-lifecycle.png)
