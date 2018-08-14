Welcome to the ControllerMouseVS17 wiki!

# Compile yourself
## Setup
* Clone Repository
* Open ...\ControllerMouseVS17\XInputDotNet-2017.04-2\XInputDotNet-2017.04-2\XInputDotNetPure.csproj
* Build with Settings: 
  * Release
  * x64
  * XInputDotNetPure
* Navigate to ...\ControllerMouseVS17\XInputDotNet-2017.04-2\XInputDotNet-2017.04-2\BinariesX64\Release
* Copy File XInputInterface.dll to ...\ControllerMouseVS17\ControllerMouse17\costura64
## Compile Final
* Open ...\ControllerMouseVS17\ControllerMouse17.sln
* Check SolutionExplorer
  * -> References -> xInputDotNetPure -> Properties -> Path: ...\ControllerMouseVS17\XInputDotNet-2017.04-2\XInputDotNet-2017.04-2\BinariesX64\Release\XInputDotNetPure.dll
  * -> costura64 -> XInputInterface.dll -> Full Path: ...\ControllerMouseVS17\ControllerMouse17\costura64\XInputInterface.dll
* Build with Settings:
  * Release
  * x64
* .exe is found in ...\ControllerMouseVS17\ControllerMouse17\bin\x64\Release