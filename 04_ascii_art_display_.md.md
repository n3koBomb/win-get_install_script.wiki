# Chapter 4: ASCII Art Display

Welcome back! In [Chapter 1: Package Management (WinGet)](01_package_management__winget__.md), we learned how the script uses WinGet to install and update software. In [Chapter 2: User Interface and Input](02_user_interface_and_input_.md), we saw how the script talks to you and listens for your choices using `echo`, `set /p`, and `choice`. And in [Chapter 3: Language Localization](03_language_localization_.md), we discovered how the script can display messages in different languages based on your selection.

Now, let's look at something purely visual! This chapter is about adding a little style and personality to the script's start using **ASCII Art Display**.

## What Problem Are We Solving?

When you run a command-line script, it can sometimes look a bit plain – just text appearing instantly. Adding a visual element, like a simple logo or banner made of characters (ASCII art), can make the script feel more welcoming and professional.

The goal here is to display a cool-looking logo right when the script starts, before the main menu appears. We want the logo lines to appear one by one, creating a small visual effect. This isn't essential for the script's function, but it's a great example of using variables, loops, and timing in Batch scripting for presentation.

## Key Concepts: Drawing with Characters

To create the ASCII art display, the script uses a few techniques we've touched upon and combines them with new ideas:

1.  **Storing the Art:** Each line of the ASCII art is stored in its own variable.
2.  **Displaying Lines:** The `echo` command is used to print each line.
3.  **Adding Color:** Special codes (stored in variables) are used to change the color of the characters, making the art more vibrant.
4.  **Creating a Delay:** The script pauses briefly after displaying each line to create a typewriter-like effect.
5.  **Looping:** A loop displays each line of the art sequentially.

Let's look at how the script does this.

### Storing ASCII Art in Variables

Just like the script stores language messages in variables (e.g., `E[1]`), it stores each line of the welcome ASCII art in variables. These variables are named `art[1]`, `art[2]`, and so on, up to `art[17]` because the main welcome art has 17 lines.

Here are the first few lines from the script's code:

```batch
:welcome
set "art[1]=      %ye_Co_f%___  _____                                        "
set "art[2]=    %ye_Co_f%.'/,-Y'     '~-.                                    "
set "art[3]=    %ye_Co_f%l.Y             \                                   "
rem ... and so on up to art[17] ...
```

*   `:welcome`: This is a label marking the start of this section.
*   `set "art[1]=..."`: This creates a variable named `art[1]` and stores the *first* line of the ASCII art within it.
*   Notice the parts like `%ye_Co_f%` and `%ma_Co_f%` inside the art lines. These are variables defined earlier in the script (near the top, like `%ye_Co_f=!ESC![33m%`) that hold special codes. When `echo` prints these codes, the command prompt interprets them as commands to change the text color (e.g., yellow, magenta). The `%dt_Co%` variable resets the color back to the default.

Each `set "art[i]=..."` line holds one horizontal slice of the image, potentially including color codes.

### Displaying Lines with a Loop and Delay

To display these 17 lines one after another with a delay, the script uses a `for /L` loop and the `ping` command for timing.

```batch
:DisplayArt
cls
for /L %%i in (1,1,17) do (
    echo !art[%%i]!
    ping -n %delay% 127.0.0.1 > nul
    REM Check if line 17 is displayed and exit the loop
    if "%%i"=="17" set "art17Displayed=yes" && goto :CheckLine17
)
rem ... goto logic follows ...
```

*   `:DisplayArt`: A label for this display routine.
*   `cls`: Clears the command prompt window.
*   `for /L %%i in (1,1,17) do (...)`: This is a loop.
    *   `for /L`: Specifies that this is a numeric loop.
    *   `%%i`: A loop counter variable (you need two `%` signs in a script, but only one in a command line).
    *   `(1,1,17)`: Specifies the loop's range: Start at 1, step by 1, end at 17. So, `%%i` will take values 1, 2, 3, ..., 17.
    *   `do (...)`: Everything inside the parentheses is executed for each value of `%%i`.
*   `echo !art[%%i]!`: Inside the loop, this command displays the current line of art. `%%i` is replaced by the loop number.
    *   When `%%i` is 1, it's `echo !art[1]!` (displays the first line).
    *   When `%%i` is 2, it's `echo !art[2]!` (displays the second line).
    *   ...and so on until 17.
    *   Remember the exclamation marks (`!!`) and `enabledelayedexpansion` (set at the top of the script)? They are needed here to correctly read the variable `art[%%i]` *inside* the loop as `%%i` changes.
*   `ping -n %delay% 127.0.0.1 > nul`: This creates a delay.
    *   `ping` is usually used to test network connections.
    *   `-n %delay%`: Tells `ping` to send `%delay%` number of packets. The variable `%delay%` is set to `1` at the start of the script, so this waits for 1 second.
    *   `127.0.0.1`: The loopback address (your own computer). This ping doesn't go out on the network.
    *   `> nul`: This redirects the output of the `ping` command (like "Pinging 127.0.0.1...") to nowhere, keeping the display clean. This is a common Batch trick for simple delays.
*   `if "%%i"=="17" set "art17Displayed=yes" && goto :CheckLine17`: This part checks if the loop counter `%%i` has reached 17 (the last line). If it has, it sets a flag variable (`art17Displayed`) and jumps to a separate label (`:CheckLine17`) to exit the display routine.

After the loop finishes displaying all 17 lines, the script uses a `goto` command (not shown in the snippet, but visible in the full code) to move from the `:CheckLine17` label to the main menu section (`:sR`).

## How it Solves the Use Case (Displaying a Welcome Logo)

Putting it all together, the script displays the welcome logo as follows:

1.  The script starts and initializes variables, including the `art` variables holding each line of the logo and the `delay` variable (set to 1).
2.  After language selection (from [Chapter 3](03_language_localization_.md)), it jumps to the `:welcome` label.
3.  It sets the `art` variables with the character strings for the logo, including color codes.
4.  It jumps to the `:DisplayArt` label.
5.  The screen is cleared (`cls`).
6.  The `for /L` loop starts counting from 1 to 17.
7.  For `%%i = 1`:
    *   `echo !art[1]!` displays the first line of the logo.
    *   `ping -n 1 ... > nul` pauses for 1 second.
8.  For `%%i = 2`:
    *   `echo !art[2]!` displays the second line.
    *   `ping -n 1 ... > nul` pauses for 1 second.
9.  ... This continues for each line...
10. For `%%i = 17`:
    *   `echo !art[17]!` displays the seventeenth (last) line.
    *   `ping -n 1 ... > nul` pauses for 1 second.
    *   The `if "%%i"=="17"` condition is true, so `art17Displayed` is set, and the script jumps to `:CheckLine17`.
11. The logic at `:CheckLine17` sees that `art17Displayed` is defined and jumps to the main menu section (`:sR`).

The result is the ASCII art logo appearing line by line on the screen with a small delay, giving a dynamic visual start before you see the menu options discussed in [Chapter 2](02_user_interface_and_input_.md).

*(Note: The script also includes another, different ASCII art section later (`:w_m_i_c-ART`) for a different menu, using the same looping and delay technique but with variables named `line` instead of `art`. The principle is identical).*

## Under the Hood: The Art Display Flow

Let's visualize the steps the script takes to show the welcome art:

```mermaid
sequenceDiagram
    participant Script
    participant Art Variables
    participant Console
    participant Delay Command

    Script->>Script: Jump to :welcome label
    Script->>Art Variables: Store each art line in art[i] variables
    Script->>Script: Jump to :DisplayArt label
    Script->>Console: Clear screen (cls)
    loop For each line i from 1 to 17
        Script->>Script: Increment loop counter i
        Script->>Script: Construct variable name (e.g., art[1])
        Script->>Art Variables: Retrieve value of !art[i]!
        Art Variables-->>Script: Return art line string (e.g., "  ___  _____ ...")
        Script->>Console: Display art line (echo)
        Script->>Delay Command: Execute ping -n %delay% ... (waits)
        Delay Command-->>Script: Wait finished
    end
    Script->>Script: After line 17, jump to :CheckLine17
    Script->>Script: Jump to :sR (main menu)
    Note over Script: Art display complete, proceed to menu
```

This diagram shows the script orchestrating the display: retrieving each line of art from its stored variables, printing it to the console, and then pausing using the delay command before repeating for the next line.

## Conclusion

In this chapter, we saw how the `win-get_install_script` uses **ASCII Art Display** to create a visually appealing welcome logo at the beginning. We learned that it stores each line of the art in variables, uses a `for /L` loop to iterate through them, displays each line with `echo`, adds color using special escape codes stored in variables like `%ye_Co_f%`, and creates a small delay between lines using the `ping` command.

While primarily for aesthetics, this section demonstrates how basic Batch scripting elements like variables, loops, and timing can be combined to create dynamic output.

In the next chapter, we will dive into how the script manages the overall sequence of actions, jumping between different parts based on your choices and conditions, using **Script Flow Control**.

[Chapter 5: Script Flow Control](05_script_flow_control_.md)
