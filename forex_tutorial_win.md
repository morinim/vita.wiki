# Scattered remarks for Windows-only environment

![Deployment diagram for a Windows-only system][2]

- For details about building source code under Windows read the [specific walkthrough][1]
- If you choose the *Windows Subsystem for Linux* approach put the shared folder outside the Ubuntu (or other guest OS) filesystem root directory. I.e. use:

  ```Shell
  c:\gp\test\vita\
  ```

  instead of

  ```Shell
  C:\Users\{user}\AppData\Local\Lxss\home\{username}\gp\test\vita\
  ```

  (*thanks to Paolo Ucchino for discovering this issue*)

[1]: win_build
[2]: img/forex02.png