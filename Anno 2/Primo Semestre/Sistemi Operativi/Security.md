Example system: Alice's laptop.

3 users:
1. Alice
    Ordinary user
2. Bob
    Curious user
3. Mallory
    Malicious user

![Alice's laptop](./images/alices-laptop.png)

We will see how the operating system reacts to different kinds of unauthorized access.

---

# Introduction

The kernel is what every resource access on a machine goes through. As such, it is *the most* security-critical program: if the kernel is compromised, nothing can be trusted.

> [!NOTE]
> *Protection* is about the rules to uphold (Bob cannot read Alice's files). *Security* is about stopping an attacker from breaking the rules. If security is not strict enough, the rules can be worked around.

The three goals of a safe operating system are:
1. Confidentiality
    Restrict read access
2. Integrity
    Restrict write access
3. Availability
    Ensure a user does not monopolize the system

The OS should be able to ensure all 3 both against accidental violations and malicious actors.

## Threat model

When analyzing the risks posed by an attacker, we must first identify them.

The *threat model* answers:
1. What needs to be protected
2. What the attacker can do
3. What can be ignored

The answer to the question of whether a system is secure depends on the threat model we are analyzing the system against.

![Differnt threat models](./images/threat-models.png)

> [!NOTE]
> There are different layers of security: the physical machines, the humans that operate it, the operating system, and the network. A system is only as secure as its weakest link: the best security-focused OS is useless if the admin password is written on a sticky note next to the machine.
> We will only focus on the operating system layer, but it's important to consider the others.

## Principle of least privilege

The most important security principle is *least privilege*: give only the minimum rights required for the task, only while they are needed, and nothing more.

# Protection

For every access, the operating system must answer the question:

> Can subect $S$ perform right $R$ on object $O$?

Where the subject is a process running under a certain user, the object is a resource, and the right is an operation. Example: "may **bob**'s process **read** the file **`/home/alices/file`**?"

## The kernel's role

Since every file access goes through a system call, the kernel can check permissions for every file access.

The kernel checks against each process' *protection domain*: a mapping of resources to allowed actions for that process.

In UNIX-like systems, the protection domain is defined by a process' *user ID*.

### Checking permission

There are 2 ways to store a subject's rights: an *access control list* or *capabilities*.

The access control list is a list kept by the object in question that stores who can do what with that object.

A capability is a marker kept by the subject that asserts that they are allowed to do something.

Both are used in real systems: on linux, `open` checks the file's permissions once, returning a file descriptor (the capability), then subsequent `read`s and `write`s check the file descriptor.

## UNIX file permissions

On UNIX systems, file permissions are kept per-file.

Each file has 3 bits associated:
- Owner permissions
    What the creator of teh file can do
- Group permissions
    What users in the same group as the file can do
- Other permissions
    What users that don't fall in the other 2 category's can do

Each bit tracks which of (read, write, execute) that group of users can do with that file.

Some programs also have a special bit in the owner field: `setuid`. Programs with this bit set, run under the calling user, but *with the file owner's rights*. This is used on UNIX for, for example, the `passwd` program: it is executable by anyone but owned by root, thus letting users change their password in the `/etc/shadow` file owned by root but without being able to access other users' passwords.

# Authentication

The question of "who are you?" is only asked once at login. If a user bypasses authentication, it has free reign to act as the compromised user.

## Answering "who"

There are 3 kinds of evidence to ensure a user is who they say the are:
- Something they know
    Passwords; can be guessed
- Something they have
    Phone, key card; can be lost
- Something they are
    Fingerprint, face; cannot be changed if leaked

*Multi-factor authentication* entails using multiple different *kinds* of evidence.

### Protecting against password guesses

The operating system protects against guessing passwords by computing an expensive hash of the password, limiting guess speed. This also protects against checking a stolen password file.

An attacker may circumvent this by pre-emptively hashing a large set of passwords.

The operating system protects against this by *salting*: each user gets a random string added to their password, before hashing.

Salting prevents general attacks using common passwords, not attacks against specific users, as the salts are not secret.

# Exploiting programs

A program that follows the rules can still be a threat:
- Trojan horse
    Program is safe on the surface
- Backdoor
    Hidden entry point
- Logic bomb
    Harmful code only runs under a certain condition
- Buffer overflow
    Allows overwriting memory

## Buffer overflow

A program that calls `strcpy` on a user-provided without checking the length can cause arbitrary code to be executed: if the buffer the string is being copied to is not big enough, `strcpy` will *overwrite the stack memory* that stores the function's return address. Since this data is controlled by the user, an attacker can overwrite the return address with an address to their own string, which can contain arbitrary instructions.

## Defending

There are different ways to defend from attackers exploiting programs:
- Removing the bug
- Noticing the attack
- Making a successful attack useless

Let's see how a successful attack can be neutralized.

### Stack canary

The compiler writes a secret randomized value after the return address, and checks against it before returning. If the value was modified, the program aborts.

### Non-executable memory

Program memory is never marked as both writeable and executable, disallowing arbitrary code execution.

### ASLR

*Address space layout randomization* randomizes where the stack, heap, and library code lives in memory each time a program is executed.

# Outside the OS

If, for example, a machine's disk gets stolen, all the rules enforced by the kernel become useless. But there are still some ways to defend against this.

## Encryption

The operating system can encrypt the data on the disk when writing it, only decrypting when reading. This is known as *encryption at rest*.

The encryption key is either calculated from the user's password or stored in a physical chip inside the device.

Encryption can also be used to disallow untrusted code.

The code's author can generate a *signature* using their private key. They can then distribute a public key that will be used to check against the file and signature to ensure that it has not been compromised. If a single bit of the file changes, it will fail the check with the public key.

This is how we can be sure that the kernel code itself is not compromised: the machine's *boot loader* checks the kernel key at every boot.

The boot loader is also checked by the *boot ROM*, physically burned into a chip. It checks that the boot loader
