In some cases, HDMI cards can go offline and need resetting. Below are steps for how to reset them into a working state.

1. Navigate to the d3 installation folder: C:\Program Files\d3 Production Suite\build\msvc\

2. With no items selected, hold shift and right-click inside the folder and select "Open command window here".

   a. Or open command prompt and type the following command:

      `cd C:\Program Files\d3 Production Suite\build\msvc\`

3. Type the following command into the prompt:

   `d3utils.exe -hdmifix`
   and hit enter

This will issue a reset command to any HDMI VFC cards connected. The cards will come back online after a few seconds.

![e15o3j4CfJilt2wbSQ7w5a81](https://github.com/KirbyLV/D3-Wiki/assets/127134899/1a306c2e-17c3-40c5-a707-d2b22a69e6cd)
