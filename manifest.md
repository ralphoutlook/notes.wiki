# Repo Manifest Notes
## fetch manifest

## manifest format
basic xml format: 
- xml tag 
- manifest tag
  - default tag
  - remote tag
  - project tag
    - action tag
      - link
      - copy

ex: 
```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <default sync-j="2"/>
  <remote
    fetch="ssh://git@tsuserver"
    name="tsu"
    />
  <project
    remote="tsu"
    revision="debian_buster/kernel"
    name="asg/uno-220.git"
    path="kernel"
    clone-depth="1"
    />
</manifest>
```