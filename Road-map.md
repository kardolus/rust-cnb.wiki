# TODO
- Write contribute_test.go

# Questions
- Can you specify a source code instead of a binary as a dependency? If so, where is it stored in the container? Path?

# Currently stuck here
```
*** EXPORTING:
2019/01/28 02:32:28 adding layer 'app' with diffID 'sha256:b83508ebdfe02b1660ebb97bcb76569652a7976088e933716cc0346e57d45e0a'
2019/01/28 02:32:29 adding layer 'config' with diffID 'sha256:a0f09e5e2d470752c7c42125b347b8923a2404f8eea35bf6a3f8928ad86c90ca'
2019/01/28 02:32:29 adding layer 'launcher' with diffID 'sha256:2ad3c2c97afc88259b030858502967f39de147e748dc42b859b50091262d8049'
2019/01/28 02:32:29 Error: failed to : cannot reuse 'org.cloudfoundry.buildpacks.rust/rustup', previous image has no metadata for layer 'org.cloudfoundry.buildpacks.rust/rustup'
Error: run lifecycle/exporter: failed with status code: 7
```