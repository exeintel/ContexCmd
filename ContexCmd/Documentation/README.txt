================================================================================
                         ContextCMD - Technical README
                             Developer: ExEintel
================================================================================

PROJECT OVERVIEW
----------------
Name:        ContextCMD
Type:        Windows Registry Tweak
Language:    Registry Script (.reg)
Platform:    Windows 7/8/10/11
License:     MIT / Freeware

TECHNICAL DETAILS
-----------------
Registry Paths Modified:
  - HKEY_CLASSES_ROOT\Directory\Background\shell\
  - HKEY_CLASSES_ROOT\Directory\shell\
  - HKEY_CLASSES_ROOT\Drive\shell\

Command Execution:
  Normal:     cmd.exe /s /k pushd "%V"
  Admin:      powershell.exe Start-Process with -Verb RunAs

Icon Source:  %SystemRoot%\System32\cmd.exe,0

UAC Integration:
  "HasLUAShield" value triggers Windows UAC shield icon overlay

FILE STRUCTURE
--------------
/
├── install.reg          # Installation script
├── uninstall.reg        # Removal script
├── ico.ico             # Icon resource (optional, uses system cmd.exe)
├── Documentation/
│   ├── instructions.txt # End-user documentation
│   ├── README.txt      # This file (technical info)
│   └── readme.md       # Project branches & development info
└── information/        # Project data & instructions

REGISTRY KEYS EXPLAINED
-----------------------
ContextCMD          - Unique identifier for normal CMD entry
ContextCMDAdmin     - Unique identifier for admin CMD entry
@="..."            - Default value (menu item text)
"Icon"=...         - Icon path
"HasLUAShield"     - Displays UAC shield icon
command\@=...      - Executable command

pushd "%V"         - Changes to directory and saves previous location
/s                 - Strip quotes from command
/k                 - Keep window open after execution

DEVELOPMENT NOTES
-----------------
• Uses PowerShell as launcher for admin elevation to avoid 
  "File not found" errors with direct cmd.exe elevation
• pushd command handles paths with spaces correctly
• %V represents the current directory in Windows context menus

CONTACT
-------
Developer: ExEintel