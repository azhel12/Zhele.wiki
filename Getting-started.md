# IDE
I'm using VS Code + PlatformIO + ST STM32 platform (and CMSIS framework) + Zhele (now as 3rd party library, but in future I'll add it as custom framework)
## How to prepare IDE and build first project
1. Download Visual Studio Code from [official site](https://code.visualstudio.com/download) and install it.
2. Run VS code, Press _Ctrl+Shift+X_ (or press _Extension_ in left sidebar), input _PlatformIO_ in search and push install.
You can get some errors about python virtual environments. There is many solutions in Internet.
3. Open _PIO Home_, push _Platforms_, check _Emedded_ and print _stm32_ and press _ST STM32_ header.
4. Press "Install" and wait.
5. Open _PIO Home_ _Home_, press _New Project_, input project name, board (examples for stm32f103) and **CMSIS** in _Framework_.
6. Copy _Zhele/Zhele_ to _lib_ folder.
7. Copy some example in src folder or create new *.cpp file
8. Edit platformio.ini for target device. In my case (stm32f103c8t6) platformio.ini like this:

```[env:genericSTM32F103C8]
platform = ststm32
board = genericSTM32F103C8
framework = cmsis
debug_tool = stlink
upload_port = stlink
build_flags = 
    -D STM32F103x8
    -std=c++17
    -O0
build_unflags =
    -std=c++11
    -Os
```
9. Build project, upload it on your device.