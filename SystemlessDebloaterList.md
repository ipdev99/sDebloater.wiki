## SystemlessDebloaterList file for Systemless Debloater (REPLACE) Magisk Module

Originally this module required a configuration file named `SystemlessDebloaterList.sh` that was sourced when the module was installed.<br>
The installation script looked for a _varable_ from this file.<br>

This could be confusing to users who are not fimilular with shell script code.<br>

The updated configuration file format is easier and more user friendly.<br>
See [[User configuration file|ConfigScript]] for more information.<br>

##### Note:
The current version of this module will look for _in-order_ the following configuration files.
- `sDebloater_config`
- `sDebloater-config.txt`
- `SystemlessDebloaterList.sh`

_`sDebloater_config` will take precedence if multiple config files are found._<br>

---

### SystemlessDebloaterList file.

##### File location and name.

Your configuration file needs to be in located in the `Download` directory on the device.<br>
_Normally `/sdcard/Download/`_

Your configuration file needs to be named.
- `SystemlessDebloaterList.sh`

---

##### Define a list of stock apps for debloating:

Include the name of the app(s) you want to hide on boot.<br>
This needs to be the actual file name of the system app.<br>
The names are style and case-sensitive.<br>
_It must match the actual file name._

Example:<br>
_Google Chrome stub_<br>
Correct : `Chrome-Stub`<br>
Incorrect : `ChromeStub`<br>
Incorrect : `chrome-stub`<br>

_YouTube_<br>
Correct : `YouTube`<br>
Incorrect : `YOUTUBE`<br>
Incorrect : `youtube`<br>

_A stub file is a placeholder app.<br>
A reduced version of the app so the full version can be downloaded.<br>
When a stub app is installed as system app, the full version will be treated as a system app._

##### File format:

This file contains a varable named `DebloatList` that is sourced when the module is installed.<br>
The app names <B>must</B> be included in the varable.<br>
The names have to be between the opening and closeing double quote `"`.<br>
The names need to be seperated by a newline, space or a mix of both.<br>

Examples:<br>
_Remove Calculator, Chrome, Google QuickSearch, YouTube and YT Music._

```
DebloatList="
Calculator
CalculatorGooglePrebuilt
Chrome
Chrome-Stub
ExactCalculator
Velvet
YouTube
YouTubeMusicPrebuilt
"
```
or
```
DebloatList="Calculator CalculatorGooglePrebuilt
Chrome Chrome-Stub
ExactCalculator
Velvet
YouTube
YouTubeMusicPrebuilt"
```

---

---
#### Systemless Debloater (REPLACE) Magisk Module. Copyright (c) zgfg @ xda-developers, 2020-2022