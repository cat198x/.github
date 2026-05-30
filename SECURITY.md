# Security policy

Catalog198x is a file-cataloguing tool, so the realistic risks are crashes,
hangs, or — worst of all — data loss when it's pointed at hostile or malformed
input (corrupt archives, crafted DATs, pathological directory trees), rather than
remote compromise. Reports are still welcome.

## Reporting

Please report suspected vulnerabilities privately to **steve@stevehill.xyz**
rather than opening a public issue. Include the input and the steps to reproduce.

This is a small project without a formal response window, but reports are read
and acted on. Once a fix ships, credit is given gladly — unless you'd rather stay
anonymous.

## Scope

In scope: the tool mishandling untrusted input (crashes, hangs, runaway memory)
or — especially — moving or deleting files it should not. Out of scope: issues in
dependencies that are better reported upstream, and theoretical concerns without
a reproduction.
