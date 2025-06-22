# Chapter 5: Script Flow Control

Welcome back! In our previous chapters, we've learned how the `win-get_install_script` uses [Chapter 1: Package Management (WinGet)](01_package_management__winget__.md) to install software, how it interacts with you using [Chapter 2: User Interface and Input](02_user_interface_and_input_.md) commands like `echo` and `choice`, how it speaks your language through [Chapter 3: Language Localization](03_language_localization_.md), and even how it adds some visual flair with [Chapter 4: ASCII Art Display](04_ascii_art_display_.md).

Now, let's talk about the "brains" of the script – how it decides what to do next. When you select an option from the menu, how does the script know which set of instructions to run? What happens if WinGet isn't installed? How does the script navigate through its different tasks? This is all thanks to **Script Flow Control**.

## What Problem Are We Solving?

Imagine reading a book that has no chapters, no page numbers, and no paragraphs – just one long, continuous stream of text. It would be very hard to follow! Similarly, without flow control, a script would simply execute every line of code from top to bottom, regardless of what you wanted it to do or what the situation on your computer is.

We need a way for the script to:

1.  **Jump** from one part of the code to another.
2.  **Make Decisions** based on conditions (like whether a file exists, what option you chose, or if a command succeeded).
3.  **Repeat** sections if necessary (though we won't cover complex loops extensively here, simple repetitions are possible).

Flow control gives our script structure and allows it to react dynamically. Think of it like following a flowchart or using a "Choose Your Own Adventure" book, where your choices determine which page you turn to next.

## Key Concepts: Directing the Script's Path

Batch scripting provides simple commands to control the flow of execution:

1.  **Labels (`:`):** These are like bookmarks in your script. They are lines that start with a colon (`:`), followed by a name (e.g., `:start`, `:winget`, `:stop`). Labels themselves don't *do* anything; they just mark a spot in the code that you can jump to.
2.  **Jumping (`goto`):** The `goto` command is how you make the script jump to a label. When the script encounters `goto label_name`, it immediately stops executing the current sequence of commands and starts executing commands from the line *after* `label_name`.
3.  **Decision Making (`if`):** The `if` command allows the script to check a condition. If the condition is true, it executes the command that follows the `if`. Often, this command is a `goto`.

Let's look at these in more detail.

### Labels (`:`)

You've already seen labels in previous chapters! For instance, the main menu section starts with `:sR`, the ASCII art display starts with `:DisplayArt`, and the WinGet handling starts with `:winget`.

```batch
:start_of_section
  rem Commands here will run after jumping to :start_of_section
  echo Doing something...
  goto another_section

:another_section
  rem Commands here will run after jumping from :start_of_section
  echo Doing something else...
```

*   `:start_of_section` and `:another_section` are labels.
*   Labels are usually placed on their own line.
*   The names can contain letters, numbers, and some symbols (like `_`).

Labels define the different "sections" or "routines" of your script.

### Jumping (`goto`)

The `goto` command is straightforward.

```batch
echo This will be displayed.
goto skip_this
echo This will NOT be displayed because we jumped over it.

:skip_this
echo Now we are here.
```

*   `goto skip_this`: Tells the script to find the line `:skip_this` and continue execution from there.

`goto` is the primary tool for navigating between the labeled sections of your script. You'll often see it at the end of a section to move to the next logical step, or paired with an `if` statement.

### Decision Making (`if`)

The `if` command is fundamental to making your script respond to different situations. The basic structure is:

`if condition command_to_run_if_true`

Or, to run multiple commands or an alternative set of commands:

```batch
if condition (
  rem Commands if condition is true
  goto a_label
) else (
  rem Commands if condition is false
  goto another_label
)
```

Common conditions include:

*   `if variable == value`: Check if a variable equals a specific text value. Use double quotes around variables and values if they might contain spaces (e.g., `if "%answer%" == "y"`).
*   `if /i variable == value`: Same as above, but ignores case (`/i` means case-insensitive).
*   `if number_variable operator number_value`: Check numeric comparisons (e.g., `if %errorlevel% == 1`). Operators include `EQU` (equal), `NEQ` (not equal), `LSS` (less than), `LEQ` (less than or equal), `GTR` (greater than), `GEQ` (greater than or equal).
*   `if exist file_or_folder_path`: Check if a file or folder exists at the given path.

The `if` command is often immediately followed by a `goto` command within parentheses, directing the script's flow based on the decision.

## Building the Flow (Use Cases)

Let's revisit parts of the script to see how `if` and `goto` work together to control the flow.

### Use Case 1: Handling the Main Menu Selection

As we saw in [Chapter 2](02_user_interface_and_input_.md), after the menu is displayed and the `choice` command captures your selection into the `option` variable, the script needs to jump to the correct section.

```batch
:sR
rem ... display menu using echo ...
choice /c 123456 /n
set "option=%errorlevel%"
echo:

if %option% == 1 (
  cls
  goto winget
) else if %option% == 2 (
  cls
  goto winget
) else if %option% == 6 (
  cls
  goto stop
) else (
  cls
  echo !%lang%[20]!
  echo !%lang%[21]!
  pause > nul
  cls
  goto welcome
)
```

*   `choice /c 123456 /n`: Waits for you to press 1, 2, 3, 4, 5, or 6.
*   `set "option=%errorlevel%"`: Stores your chosen number (1-6) in the `option` variable.
*   `if %option% == 1 ( ... goto winget )`: If the `option` variable is exactly `1`, clear the screen (`cls`) and jump to the code section labeled `:winget`.
*   `else if %option% == 2 ( ... goto winget )`: If the first `if` was false, check if `option` is `2`. If true, clear the screen and also jump to `:winget` (since options 1 and 2 both use the WinGet logic).
*   `else if %option% == 6 ( ... goto stop )`: If the previous `if`s were false, check if `option` is `6`. If true, clear the screen and jump to the code section labeled `:stop`.
*   `else ( ... goto welcome )`: If *none* of the previous `if` conditions were true (meaning you pressed a key `choice` accepted, but it wasn't 1, 2, or 6), this `else` block runs. It displays an "Invalid option" message, waits for you to press Enter (`pause > nul`), clears the screen, and then uses `goto welcome` to jump all the way back to the beginning, before the ASCII art, effectively restarting the main interaction flow.

This series of `if...else if...else` statements paired with `goto` creates the multi-branching menu navigation.

### Use Case 2: Checking and Installing WinGet

Another crucial flow control example is the check to see if WinGet is already installed. The script only needs to run the installation steps if WinGet is *not* found.

```batch
:winget
if exist "%winGet_Pe%" (
  echo %gr_Co_f%WinGet found, skipping installation.%dt_Co%
  %sleep%
  rem ... script proceeds to use winget here ...
  if %option% == 1 (
    rem ... VS Code install logic ...
    goto vs_exten
  ) else if %option% == 2 (
    rem ... Update all logic ...
    pause > nul
    exit
  )
) else (
  echo %rd_Co_f%WinGet not found, installing...%dt_Co%
  timeout /t 2 /nobreak
  rem ... PowerShell commands to download and install WinGet ...
  %pws_e% %ExPy_Bs_Cd% "Invoke-WebRequest ..."
  %pws_e% %ExPy_Bs_Cd% "Add-AppxPackage ..."
  if errorlevel neq 0 (
    rem ... handle installation error ...
    goto error
  )
  goto winget
)
```

*   `:winget`: The label that the script jumps to from the main menu if option 1 or 2 is selected.
*   `if exist "%winGet_Pe%" ( ... )`: This checks if the folder specified by the `%winGet_Pe%` variable exists. If it does (meaning WinGet is likely installed), the commands inside the first set of parentheses `(...)` are executed.
    *   `echo WinGet found...`: A message is displayed.
    *   `%sleep%`: A small delay.
    *   The script then continues *within this `if` block* to perform the requested WinGet action (install VS Code or update all), using further `if %option% == ...` checks. After completing the action, it jumps to the next relevant section (`goto vs_exten`) or exits (`exit`).
*   `else ( ... )`: If the `if exist` condition is false (WinGet is *not* found), the commands inside the `else` block are executed.
    *   `echo WinGet not found...`: A message is displayed.
    *   `timeout /t 2 /nobreak`: A small delay.
    *   `%pws_e% ...`: The PowerShell commands to download and install WinGet are executed.
    *   `if errorlevel neq 0 ( ... goto error )`: After the PowerShell installation command, this checks a special Batch variable called `errorlevel`. Most commands set `errorlevel` to `0` on success and a non-zero number on failure. If the installation failed (`errorlevel` is not 0), the script jumps to the `:error` handling section.
    *   `goto winget`: **This is a key part of the flow.** If the installation commands finished *without* setting a non-zero `errorlevel` (meaning they likely succeeded), the script jumps *back to the beginning of the `:winget` section*. It does this so the `if exist "%winGet_Pe%"` check runs *again*. This time, assuming the installation worked, the `if exist` condition should be true, and the script will proceed into the first `if` block to perform the requested WinGet action (install/update). This creates a self-correcting loop: try installing, then check again.

This use of `if exist` for a conditional check and `goto` to either proceed or loop back after an action demonstrates sophisticated flow control.

## Under the Hood: The Decision Map

Let's visualize the flow controlled by `if` and `goto` using the main menu as an example:

```mermaid
sequenceDiagram
    participant User
    participant Script
    participant Menu Section
    participant WinGet Section
    participant Stop Section
    participant Welcome Section

    Script->>Menu Section: Jump to :sR
    Menu Section->>User: Display menu (echo)
    Menu Section->>Script: Wait for input (choice)
    User->>Script: Provide input (press a key)
    Script->>Menu Section: choice sets errorlevel/option
    Menu Section->>Menu Section: Evaluate if %option% == ... (Decision)
    alt option == 1 or 2
        Menu Section->>WinGet Section: Jump to :winget (goto winget)
        Note over WinGet Section: Perform WinGet task...
        WinGet Section->>Script: Task complete / Check errorlevel / More goto
    alt option == 6
        Menu Section->>Stop Section: Jump to :stop (goto stop)
        Note over Stop Section: Display exit message...
        Stop Section->>Script: Exit script (exit)
    else Invalid option
        Menu Section->>Menu Section: Display error (echo)
        Menu Section->>Menu Section: Wait for pause (pause)
        Menu Section->>Welcome Section: Jump back to :welcome (goto welcome)
        Note over Welcome Section: Redisplay ASCII art and menu...
    end

```

This diagram shows how the main menu (`:sR`) acts as a central hub. Based on the user's input captured by `choice` and evaluated by `if`, the script is directed to different sections (`:winget`, `:stop`, or back to `:welcome`) using `goto`. Each section then performs its task and might use further `if`/`goto` statements internally (like the `:winget` section looping back or jumping to `:error`).

## Conclusion

In this chapter, we learned about **Script Flow Control**, the essential concept that allows our Batch script to navigate through different tasks dynamically. We explored how **Labels** (`:`) mark specific locations in the code, how the **`goto`** command is used to jump directly to these labels, and how the **`if`** command enables the script to make decisions based on conditions. By combining `if` and `goto`, the script can execute different code paths based on user input, system checks (like `if exist`), or the success/failure of previous commands (`errorlevel`). This gives the script its interactive and adaptive behavior.

Understanding flow control is key to reading and writing any script that needs to do more than just run a fixed sequence of commands.

In the next chapter, we will look at how the script handles unexpected problems and errors using **Error Handling** techniques.

[Chapter 6: Error Handling](06_error_handling_.md)