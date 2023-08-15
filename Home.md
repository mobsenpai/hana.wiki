Welcome to the dotfiles wiki!

# Other useful functions

***

### Arkenfox

```
// Arkenfox User.js
${builtins.readFile "${pkgs.arkenfox}/share/arkenfox/user.js"}

// Arkenfox overrides
user_pref('keyword.enabled', true);
user_pref("privacy.resistFingerprinting", false);
user_pref('privacy.resistFingerprinting.letterboxing', false);
user_pref('privacy.sanitize.sanitizeOnShutdown', false);
user_pref('privacy.clearOnShutdown.offlineApps', false);
user_pref("browser.startup.page", 3);
user_pref("browser.newtabpage.enabled", true);
user_pref("media.eme.enabled", true);
user_pref("network.http.referer.XOriginPolicy", 0);
```

***

# System info

### How to move to a new system?
* Update files in hosts/"system name". Eg. "acer", It is my main system so If I have another secondary system I will just make new host like "secsystem" and update flake, If I have to shift to a new main system I will just update the "acer" folder files.__

### How to nixos rebuild?
type in terminal -> sudo nixos-rebuild switch --flake .#hostname (acer in my case)