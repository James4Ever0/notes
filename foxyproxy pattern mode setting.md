---
created: 2026-11-30T03:23:09+08:00
modified: 2026-11-30T03:25:57+08:00
---

# foxyproxy pattern mode setting

first import this to the proxy using rule mode

```json
[
  {
    "include": "exclude",
    "type": "regex",
    "title": "10.*.*.*",
    "pattern": "^(http|ws)s?://10(\\.\\d+){3}(:\\d{1,5})?/",
    "active": true
  },
  {
    "include": "exclude",
    "type": "regex",
    "title": "127.*.*.*",
    "pattern": "^(http|ws)s?://127(\\.\\d+){3}(:\\d{1,5})?/",
    "active": true
  },
  {
    "include": "exclude",
    "type": "regex",
    "title": "172.16.*.*",
    "pattern": "^(http|ws)s?://172\\.16(\\.\\d+){2}(:\\d{1,5})?/",
    "active": true
  },
  {
    "include": "exclude",
    "type": "regex",
    "title": "192.168.*.*",
    "pattern": "^(http|ws)s?://192\\.168(\\.\\d+){2}(:\\d{1,5})?/",
    "active": true
  },
  {
    "include": "exclude",
    "type": "regex",
    "title": "localhost",
    "pattern": "^(http|ws)s?://localhost(:\\d{1,5})?/",
    "active": true
  },
  {
    "include": "include",
    "type": "wildcard",
    "title": "All",
    "pattern": "*",
    "active": true
  },
  {
    "include": "exclude",
    "type": "regex",
    "title": "multicast-local",
    "pattern": "^(http|ws)s?://.+\\.local(:\\d{1,5})?/",
    "active": true
  }

```

then select "proxy by pattern" in control panel drop down

do not select "direct" or any other proxy name in the dropdown.
