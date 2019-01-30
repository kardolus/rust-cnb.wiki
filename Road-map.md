# TODO
- Write contribute_test.go

# Questions

# Currently stuck here
```
 2019-01-29 23:39:28 ⌚  Guillermos-MacBook-Pro-2 in ~/workspace/rust-cnb
± gk |WIP {1} U:2 ✗| → .bin/pack build rustapp --builder my-builder --buildpack org.cloudfoundry.buildpacks.rust -p integration/testdata/simple_app/ --no-pull
2019/01/29 23:39:35 Using user provided builder image 'my-builder'
2019/01/29 23:39:35 Selected run image 'cfbuildpacks/cflinuxfs3-cnb-experimental:run' from stack 'org.cloudfoundry.stacks.cflinuxfs3'

*** DETECTING WITH MANUALLY-PROVIDED GROUP:
No version for 'org.cloudfoundry.buildpacks.rust' buildpack provided, will use 'org.cloudfoundry.buildpacks.rust@latest'
2019/01/30 04:39:41 Trying group of 1...
2019/01/30 04:39:41 ======== Results ========
2019/01/30 04:39:41 Error: failed to write buildpack group: open /workspace/group.toml: permission denied
2019/01/30 04:39:41 Rust Buildpack: pass
Error: run detect container: failed with status code: 1
```