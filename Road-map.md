# TODO 
1. In Dependency Layer download and unpack the artifact
2. If a target folder exists, move it to the app layer (if cached key is different from Cargo.lock-based key)
3. Build the app in a new layer
4. Move target folder to cache (if Cargo.lock-based key is different than cached key)

# Questions


# Currently stuck here
- App does not start when --clear-cache flag is omitted. 