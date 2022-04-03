## User configuration file for Systemless Debloater (REPLACE) Magisk Module

The configuration (config) file is just a list of the app(s) you want to keep from running on boot.<br>
This list will be imported when the module is installed.<br>

##### File location and name.

Your configuration file needs to be in located in the `Download` directory on the device.<br>
_Normally `/sdcard/Download/`_

Your configuration file needs to be named one of the following.
- `sDebloat_config`
- `sDebloat-config.txt`

<!---
- `SystemlessDebloaterList.sh`
-->

_`sDebloat_config` will take precedence if multiple config files are found._

---

<!--- [ Set by defualt so it does not need to be included in the config script. ]
##### Troubleshooting.

There are two options that can be added to the config file for extra troubleshooting.
These will increase the log file by adding 

VerboseLog			# More aggressive logging.
# MultiDebloat		# Search for all instances of system apps for debloating.
-->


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
- The file name of the app.
- One name per line.

Example:<br>
_Remove Calculator, Chrome, Google QuickSearch, YouTube and YT Music._

```
Calculator
CalculatorGooglePrebuilt
Chrome
Chrome-Stub
ExactCalculator
Velvet
YouTube
YouTubeMusicPrebuilt
```

The imported list would be identical to this config file.

---

You can add notes and comments to the config file.<br>
Comments are marked by the `#` symble.<br>
_Comments will not be imported._<br>

Example:<br>
_Remove Calculator, Chrome, YouTube and YT Music._<br>
_Google QuickSearch (Velvet) will not be imported since it is marked as a comment._

```
## User configuration file for Systemless Debloater (REPLACE) Magisk Module
## Copyright (c) zgfg @ xda-developers, 2020-2022

Calculator
CalculatorGooglePrebuilt
Chrome
Chrome-Stub
ExactCalculator
# Velvet
YouTube
YouTubeMusicPrebuilt
```

The imported list will be:
```
Calculator
CalculatorGooglePrebuilt
Chrome
Chrome-Stub
ExactCalculator
YouTube
YouTubeMusicPrebuilt
```
---
Example:<br>
_Remove Calculator, Chrome, YouTube and YT Music._<br>
_Google QuickSearch (Velvet) will not be imported since it is marked as a comment._

```
## User configuration file for Systemless Debloater (REPLACE) Magisk Module
## Copyright (c) zgfg @ xda-developers, 2020-2022

## List of stock apps for debloating:

Calculator
CalculatorGooglePrebuilt	# Google Calculator
Chrome						# Chrome Browser
Chrome-Stub					# Chrome Browser
ExactCalculator				# LineageOS Calculator
# Velvet						# Google Quick Search
YouTube						# Google YouTube
YouTubeMusicPrebuilt		# Google YouTube Music
```

The imported list will be:
```
Calculator
CalculatorGooglePrebuilt
Chrome
Chrome-Stub
ExactCalculator
YouTube
YouTubeMusicPrebuilt
```
---

---
#### Copyright (c) zgfg @ xda-developers, 2020-2022