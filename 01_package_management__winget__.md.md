# Chapter 1: Package Management (WinGet)

Welcome to the first chapter of our tutorial for the `win-get_install_script`! This script is designed to make installing and updating software on Windows much easier. Think of it as your personal assistant for getting programs onto your computer.

In this chapter, we'll explore the very heart of the script's power: **Package Management using WinGet**.

## What Problem Are We Solving?

Imagine you just set up a new Windows computer. You need essential software like a web browser, a code editor (like VS Code), a media player, and so on. Normally, you would:

1.  Open your web browser.
2.  Search for each program individually (e.g., "download VS Code").
3.  Go to the official website (making sure it's the *real* one!).
4.  Find the download link for the correct version for your computer.
5.  Download the installer file.
6.  Find the downloaded file and run it.
7.  Click through the installation wizard (Next, Agree, Next, Finish...).
8.  Repeat this for *every* program.

This can take a long time! And what about updates? You have to repeat much of this process or use each program's built-in updater, which isn't always automatic.

Wouldn't it be great if you could just tell your computer, "Install VS Code" or "Update everything," and it just *did* it? That's what package management helps with!

## What is Package Management?

Think of package management like an "App Store" for your computer's desktop programs. Instead of visiting many different websites and manually downloading installers, you use a single tool (a "package manager") to fetch, install, and update software from a trusted source (a "repository").

Windows has its own built-in package manager called **WinGet**. It's a command-line tool, which means you interact with it by typing commands into the Command Prompt or PowerShell.

Our script uses WinGet to automate these tasks, turning multiple manual steps into a few simple commands.

## How the Script Uses WinGet

The `win-get_install_script` leverages WinGet for two main purposes:

1.  **Installing specific software:** For example, installing VS Code.
2.  **Updating installed software:** Checking for and installing updates for many of your programs at once.

But before it can use WinGet, the script needs to make sure WinGet is actually *installed* and available on your system.

### Step 1: Checking if WinGet is There

The script first checks if WinGet is already installed on your computer. WinGet is part of the "App Installer" package from the Microsoft Store. The script looks for the folder where this package is typically located.

Here's a simplified idea of how it checks (referencing variables defined earlier in the script):

```batch
set "winGet_Pe=%ProgramFiles%\WindowsApps\Microsoft.DesktopAppInstaller_*"
rem ... other setup ...

:winget
if exist "%winGet_Pe%" (
  echo WinGet found, skipping installation.
  rem ... proceed to use winget ...
) else (
  echo WinGet not found, installing...
  rem ... proceed to install winget ...
)
rem ... rest of the script ...
```

*   `set "winGet_Pe=..."`: This line (from the very beginning of the script) stores the typical path to the WinGet installation directory in a variable called `winGet_Pe`.
*   `if exist "%winGet_Pe%" (...)`: This is the core check. The `if exist` command checks if a file or folder exists at the path stored in the `winGet_Pe` variable.
*   If the folder exists, the script knows WinGet is installed and proceeds to the next steps (using WinGet).
*   If the folder *doesn't* exist, the script knows it needs to install WinGet first.

### Step 2: Installing WinGet (If Needed)

If WinGet isn't found, the script downloads the WinGet installer package and installs it using PowerShell commands.

```batch
set "pws_e=powershell.exe"
set "ExPy_Bs_Cd=-ExecutionPolicy Bypass -Command"
rem ... other setup ...

:winget
if exist "%winGet_Pe%" (
  rem ... WinGet found logic ...
) else (
  echo WinGet not found, installing...
  timeout /t 2 /nobreak
  %pws_e% %ExPy_Bs_Cd% "Invoke-WebRequest -Uri https://github.com/microsoft/winget-cli/releases/latest/download/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle -OutFile C:\Users\%username%\WinGet.msixbundle"
  %pws_e% %ExPy_Bs_Cd% "Add-AppxPackage C:\Users\%username%\WinGet.msixbundle"
  if errorlevel neq 0 (
    rem ... handle installation error ...
  )
  goto winget
)
```

*   `set "pws_e=powershell.exe"` and `set "ExPy_Bs_Cd=..."`: These lines define variables to make calling PowerShell easier.
*   `%pws_e% %ExPy_Bs_Cd% "Invoke-WebRequest ..."`: This command tells PowerShell to download a file from a web address (the WinGet installer on GitHub) and save it to a temporary location (`C:\Users\%username%\WinGet.msixbundle`).
*   `%pws_e% %ExPy_Bs_Cd% "Add-AppxPackage ..."`: This command tells PowerShell to install the downloaded package file (`.msixbundle`). This is how Windows App Installer packages are installed.
*   `goto winget`: After attempting installation, the script jumps back to the `:winget` label. This time, the `if exist "%winGet_Pe%"` check should pass (assuming installation was successful), and the script will proceed.

*Note: Installing software often requires Administrator rights. While the provided script snippet has the Administrator check commented out (`@REM`), in a real scenario or for reliable installation, you would typically need to run the script as an Administrator.*

### Step 3: Using WinGet to Install or Update

Once WinGet is confirmed to be installed, the script uses simple `winget` commands based on the option you selected from the menu.

Let's look at the code snippets for installing VS Code (Option 1) and updating all apps (Option 2):

```batch
set "win=winget"
rem ... other setup ...

:winget
if exist "%winGet_Pe%" (
  echo WinGet found, skipping installation.
  %sleep%
  if %option% == 1 (
    rem ... delete temp file ...
    echo Installing VS Code...
    %win% install --id=Microsoft.VisualStudioCode -e
    rem ... check if VS Code installed ...
  ) else if %option% == 2 (
    %win% list
    rem ... ask to continue ...
    %win% update --all
    rem ... success message ...
    pause > nul
    exit
  )
  rem ... other options ...
) else (
  rem ... winget installation logic ...
)
```

*   `set "win=winget"`: This variable stores the simple command `winget`.
*   `if %option% == 1 (...)`: If you chose Option 1 (Install VS Code).
    *   `%win% install --id=Microsoft.VisualStudioCode -e`: This is the core command.
        *   `%win%`: Runs the `winget` command.
        *   `install`: Tells WinGet to install a package.
        *   `--id=Microsoft.VisualStudioCode`: Specifies *which* package to install using its unique ID. WinGet looks up this ID in its repositories to find the correct installer.
        *   `-e`: Ensures the exact ID is matched.
*   `if %option% == 2 (...)`: If you chose Option 2 (Update all apps).
    *   `%win% list`: This command lists all applications that WinGet knows about on your system. This is often done before an update so you can see what might be updated.
    *   `%win% update --all`: This is the core command.
        *   `%win%`: Runs the `winget` command.
        *   `update`: Tells WinGet to look for updates.
        *   `--all`: Specifies that WinGet should check *all* installed packages it knows about and update any that have newer versions available in the repositories.

These simple commands replace the manual steps of searching, downloading, and clicking through installers!

## Under the Hood: The WinGet Flow

Let's visualize the basic steps involved when the script uses WinGet to install software.

```mermaid
sequenceDiagram
    participant User
    participant Script
    participant WinGet
    participant WinGet Repo
    participant Windows Installer

    User->>Script: Select Option 1 (Install VS Code)
    Script->>Script: Check if WinGet exists
    alt WinGet not found
        Script->>WinGet Repo: Download WinGet installer
        WinGet Repo-->>Script: Installer package (.msixbundle)
        Script->>Windows Installer: Install WinGet package
        Windows Installer-->>Script: Installation result
        Script->>Script: Verify WinGet is now available
    end
    Script->>WinGet: Run "winget install --id=Microsoft.VisualStudioCode"
    WinGet->>WinGet Repo: Look up package ID and find installer URL
    WinGet Repo-->>WinGet: Installer URL
    WinGet->>WinGet Repo: Download VS Code installer
    WinGet Repo-->>WinGet: VS Code installer (.exe/.msi)
    WinGet->>Windows Installer: Run VS Code installer
    Windows Installer-->>WinGet: Installation result
    WinGet-->>Script: Command result (success/failure)
    Script->>User: Display installation status
```

This diagram shows how the script acts as an orchestrator, telling WinGet what to do. WinGet then communicates with its online repositories to find and download the software, and finally uses the standard Windows Installer service to perform the actual installation on your system. Updating follows a similar pattern, but WinGet first checks installed versions against the repository.

## Conclusion

In this chapter, we learned how our `win-get_install_script` uses **WinGet**, the Windows Package Manager, to automate the process of installing and updating software. We saw how the script checks if WinGet is present, installs it if necessary, and then uses simple `winget` commands like `install` and `update --all` to manage applications without manual downloads and clicks.

This core function saves time and makes keeping your software up-to-date much simpler!

In the next chapter, we'll look at how the script interacts with you, the user, presenting options and getting your input using **User Interface and Input** techniques.

[Chapter 2: User Interface and Input](02_user_interface_and_input_.md)