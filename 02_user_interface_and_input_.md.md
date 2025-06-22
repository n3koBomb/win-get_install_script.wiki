# Chapter 2: User Interface and Input

Welcome back! In [Chapter 1: Package Management (WinGet)](01_package_management__winget__.md), we learned how the script uses WinGet to automatically install and update software. But before the script can *do* anything, it needs to know *what* you want it to do!

This is where the concepts of **User Interface and Input** come in. This chapter is all about how the script talks to you and how you talk back to the script.

## What Problem Are We Solving?

Imagine you're running a script that can do several things: install a specific program, update *all* your programs, or just exit. How does the script ask you which action you want to take? And how do you tell it your choice?

In the world of command-line scripts (like our `.bat` file), we don't have fancy buttons or checkboxes. We interact using text! The script needs to display messages and options as text, and you need to provide your selection by typing text or pressing a key.

This is similar to how many simple command-line tools or older computer programs interact – they show you information and wait for your text-based response. Our script uses basic Windows Batch scripting commands to achieve this interaction.

## Key Concepts: Talking To and Listening From the User

Our script uses two main ways to interact with you:

1.  **Displaying Information:** Showing text, messages, instructions, and menus.
2.  **Getting Input:** Asking you questions or presenting options and waiting for you to respond.

Let's look at the specific commands used for these tasks.

### Displaying Information with `echo`

The simplest way for a batch script to display text is using the `echo` command. Think of `echo` like the script saying something out loud.

```batch
echo Hello!
echo This is the menu:
echo ------------------
```

*   `echo`: Prints whatever follows it to the command prompt window.
*   `echo Hello!`: Displays the text "Hello!".
*   `echo:`, `echo.` or `echo ""`: These variations are often used to print a blank line, making the output easier to read.

The script uses `echo` extensively to show welcome messages, explain options in a menu, display status updates (like "Installing VS Code..."), and show success or error messages.

Look at this snippet from the `sR` section of the script:

```batch
:sR
setlocal enabledelayedexpansion
echo !%lang%[1]!
echo ---------------------------------------------------------------------------------------------------------------------------
echo !%lang%[2]!
echo !%lang%[3]!
echo ---------------------------------------------------------------------------------------------------------------------------
echo:
echo %gr_Co_f%[1]%dt_Co% - !%lang%[4]!
rem ... more echo lines for menu options ...
```

*   `echo !%lang%[1]!`: This uses `echo` to display text. The `!%lang%[1]!` part looks complicated, but it's just how the script pulls message number 1 from the selected language (we'll cover this in the next chapter!). For now, just know `echo` is putting that message on the screen.
*   `echo ----...`: Displays a line of dashes for formatting.
*   `echo:`: Prints a blank line for spacing.
*   `echo %gr_Co_f%[1]%dt_Co% - !%lang%[4]!`: Displays a menu option, including some fancy color codes ( `%gr_Co_f%` and `%dt_Co%`) that make the `[1]` green (more on colors in [Chapter 4: ASCII Art Display](04_ascii_art_display_.md)).

So, `echo` is the script's primary tool for showing you what's happening and what your options are.

### Getting Input with `set /p`

Sometimes, you need to ask the user for a simple piece of text input, like a "Yes" or "No" answer, or perhaps a name. The `set /p` command is used for this.

```batch
set /p username=Please enter your name:
echo Hello, %username%!
```

*   `set /p variable=PromptText`: Displays `PromptText` and waits for the user to type something and press Enter. The typed text is then stored in the specified `variable`.

Our script uses `set /p` for questions that expect a "y" or "n" response, like asking if you want to continue or start a program after installation.

Here's an example from the `winget` section, asking if you want to continue with updates:

```batch
set /p continue=!%lang%[19]! !%lang%[24]!
if /i "%continue%" neq "y" goto stop
```

*   `set /p continue=...`: Displays the prompt (which includes message 19 and 24 from the selected language, likely something like "Shall we continue? (y / n)").
*   The script waits here until you type something and press Enter.
*   Your input is stored in the `continue` variable.
*   `if /i "%continue%" neq "y" goto stop`: This line checks if the value stored in `continue` (ignoring case, `/i`) is *not* equal to "y". If it's anything other than "y", the script jumps to the `:stop` section.

`set /p` is great for open-ended text input or simple yes/no confirmations where the user has to press Enter.

### Getting Input with `choice`

When you have a fixed list of numbered or lettered options that the user needs to select from, the `choice` command is often more suitable than `set /p`. `choice` waits for the user to press a *single key* corresponding to one of the allowed options and sets a special variable (`errorlevel`) based on which key was pressed.

```batch
choice /c YN /m "Do you want to continue?"
if %errorlevel% == 1 (
  echo You chose Yes.
) else (
  echo You chose No.
)
```

*   `choice /c Characters`: Specifies the allowed keys the user can press.
*   `/m "Message"`: Displays a message before the prompt.
*   `choice` waits for one of the keys listed in `/c`.
*   After the user presses a key, `choice` sets the `%errorlevel%` variable. `%errorlevel%` will be `1` if the *first* character in `/c` was pressed, `2` if the *second*, and so on.

Our script uses `choice` for the main menu because it presents a list of numbered options (1, 2, 3, etc.).

Here's the relevant part from the `sR` section, right after the menu is displayed using `echo`:

```batch
rem ... echo lines display the menu ...
choice /c 123456 /n
set "option=%errorlevel%"
rem ... if statements check the option ...
```

*   `choice /c 123456 /n`: This command waits for you to press one of the keys 1, 2, 3, 4, 5, or 6.
    *   `/c 123456`: Specifies that only these keys are accepted.
    *   `/n`: Hides the default prompt `[C1]` (or similar) and just waits for the key press after the message (or after the `echo`'d menu).
*   `set "option=%errorlevel%"`: After `choice` runs, it sets `%errorlevel%`. If you pressed `1`, `%errorlevel%` is 1. If you pressed `6`, `%errorlevel%` is 6. This line copies that value into a regular variable named `option`, which is easier to work with.
*   The script then uses `if %option% == 1 (...) else if %option% == 2 (...)` and so on to figure out which option you selected and jump to the correct part of the script using `goto`.

`choice` is excellent for presenting a list of distinct actions and getting a single-key selection.

## Building the Menu Interaction (Use Case)

Let's see how `echo` and `choice` work together to create the main menu interaction you see when you first run the script (after the initial language selection and ASCII art).

The goal is to display a list of numbered options and then react based on which number the user types.

1.  **Display the Menu:** The script uses multiple `echo` commands (referencing the language-specific messages) to print the welcome text and each menu option with its corresponding number.
    ```batch
    echo !%lang%[1]!
    rem ... welcome messages ...
    echo %gr_Co_f%[1]%dt_Co% - !%lang%[4]!
    echo %gr_Co_f%[2]%dt_Co% - !%lang%[5]!
    rem ... and so on for other options ...
    ```
    *This prints the menu text to the console.*

2.  **Wait for Selection:** Immediately after displaying the menu, the `choice` command is used to wait for the user to press a key corresponding to a valid option.
    ```batch
    choice /c 123456 /n
    ```
    *The script pauses here, waiting for a key press.*

3.  **Capture the Selection:** The result of `choice` (which key was pressed) is stored in the `errorlevel` variable, which is then copied to the `option` variable.
    ```batch
    set "option=%errorlevel%"
    ```
    *The `option` variable now holds the number corresponding to the user's choice.*

4.  **Act on the Selection:** A series of `if` statements checks the value of the `option` variable and uses `goto` to direct the script to the code section that handles that specific option (e.g., the `winget` section for options 1 and 2, the `stop` section for option 6, or an error message for invalid input).
    ```batch
    if %option% == 1 (
      cls
      goto winget
    ) else if %option% == 2 (
      cls
      goto winget
    )
    rem ... other options and error handling ...
    ```
    *The script now knows what the user wants and proceeds to the relevant code.*

This combination of `echo` for output and `choice` for input is a fundamental pattern for creating interactive menus in batch scripts.

## Under the Hood: The Interaction Flow

Let's visualize the simple back-and-forth between the user and the script for the main menu:

```mermaid
sequenceDiagram
    participant User
    participant Script

    Script->>User: Display Menu Text (using echo)
    Script->>Script: Run choice command (waits for input)
    User->>Script: Press a key (e.g., '1')
    Script->>Script: choice sets errorlevel based on key
    Script->>Script: Read errorlevel into 'option' variable
    Script->>Script: Check 'option' variable (using if)
    Script->>Script: Jump to correct section (using goto)
    Script->>User: Display messages for selected action (using echo)
    Note over Script: Script now performs the task (e.g., calls winget)
```

This diagram shows how the script uses `echo` to present information, `choice` to wait for a specific type of input (a single key from a set list), captures the result (`errorlevel`/`option`), and then makes decisions (`if`) about where to go next (`goto`).

## Conclusion

In this chapter, we explored how the `win-get_install_script` interacts with you, the user. We learned how the `echo` command is used to display text, including messages and menu options, and how `set /p` and `choice` are used to get input. Specifically, we saw how `choice` is crucial for presenting the main menu and capturing your selection by checking the `errorlevel` variable.

Understanding these basic input/output commands is key to seeing how the script guides you through its functions.

In the next chapter, we'll look at how the script handles displaying messages in different languages using **Language Localization** techniques.

[Chapter 3: Language Localization](03_language_localization_.md)