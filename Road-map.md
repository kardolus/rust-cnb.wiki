# TODO
- Start with detect cmd/detect/main.go
- Then build cmd/build/main.go; Work happens here: modules/modules.go - Contribute()

# Questions
- Do people ever use rust without Cargo? Otherwise may want a Cargo buildpack
- How do users select rust versions (analogues would be how do people set node versions) -> This will be done using the user facing buildpack.yml in this format:
```
---
rust:
  version: 1.2.3-nightly
```
