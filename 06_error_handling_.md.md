# Chapter 6: Error Handling

Welcome back! In our journey through the `win-get_install_script`, we've learned about [Chapter 1: Package Management (WinGet)](01_package_management__winget__.md), [Chapter 2: User Interface and Input](02_user_interface_and_input_.md), [Chapter 3: Language Localization](03_language_localization_.md), [Chapter 4: ASCII Art Display](04_ascii_art_display_.md), and [Chapter 5: Script Flow Control](05_script_flow_control_.md). We've seen how the script manages software, talks to you, speaks different languages, looks good, and makes decisions about which path to follow.

But what happens when something goes wrong? What if WinGet fails to download, or an installation doesn't complete properly? A good script shouldn't just stop or pretend everything worked. It should detect the problem, tell you about it, and ideally, give you options to fix it or try again. This is where **Error Handling** comes into play.

## What Problem Are We Solving?

Commands you run in a script don't always succeed. Think about trying to download a file from the internet – the website might be down, your internet connection might drop, or the file might not exist. If your script just continued after a failed download attempt, it would likely crash later when it tried to use the file that wasn't actually downloaded.

We need a way for the script to:

1.  **Detect Failure:** Know when a command didn't work as expected.
2.  **Report the Problem:** Tell the user clearly that something went wrong.
3.  **Provide Guidance:** Direct the user on what to do next (e.g., show an error message, offer to retry).

This prevents the script from "failing silently" (where it breaks without telling you why) and makes it much more robust and user-friendly.

## Key Concept: The `errorlevel` Variable

In Batch scripting, there's a special built-in variable called `errorlevel`. After almost every command finishes running, it sets a value in `errorlevel` to indicate its success or failure.

*   If `errorlevel` is **0**, the command usually succeeded.
*   If `errorlevel` is **non-zero** (e.g., 1, 2, 99, etc.), the command usually failed. Different non-zero numbers might indicate different types of failure, but often, just knowing it's *not* 0 is enough to know something went wrong.

This `errorlevel` variable is the script's primary tool for basic error detection.

## Using `errorlevel` with `if`

Just like we used the `if` command to check user input (`if %option% == 1`), we can use `if` to check the value of `errorlevel`. A common pattern is to run a command and then immediately check `errorlevel` to see if it failed.

```batch
rem Run a command, e.g., install something
%win% install --id=Some.Package -e

rem Check if the command failed
if errorlevel neq 0 (
  echo %rd_Co_f%Error detected!%dt_Co%
  rem Now jump to a section that handles errors
  goto error_handler
)

rem If we reach here, the command likely succeeded
echo %gr_Co_f%Command succeeded!%dt_Co%

:error_handler
rem ... code to handle the error ...
```

*   `%win% install ...`: This line runs the command. After it finishes, `errorlevel` is set.
*   `if errorlevel neq 0 (...)`: This checks if the value of `errorlevel` is *not equal to* 0.
    *   If the command failed (`errorlevel` is non-zero), the code inside the parentheses is executed. This usually involves displaying an error message and jumping (`goto`) to a dedicated error handling section.
    *   If the command succeeded (`errorlevel` is 0), the `if` condition is false, and the script skips the parentheses block and continues with the next line.
*   `:error_handler`: This is a label where the script jumps if an error is detected.

Using `if errorlevel neq 0` after important commands (like calling `winget` or `powershell`) allows the script to react specifically when those commands fail.

## The Error Section (`:error`)

In our `win-get_install_script`, when a critical command fails, the script often jumps to a label called `:error`. This section is designed to inform the user and provide options.

Here's a simplified look at the `:error` section:

```batch
:error
cls
echo !%lang%[22]!
set /p answer=!%lang%[23]! !%lang%[24]!:
if /i "%answer%" neq "j" goto stop
goto welcome
rem The line below this in the actual script seems misplaced
if errorlevel neq 0 (
  echo !%lang%[25]! %errorlevel%
  pause
)
```

*   `:error`: This is the label the script jumps to when `if errorlevel neq 0` triggers after a command like WinGet installation.
*   `cls`: Clears the screen for a clean error display.
*   `echo !%lang%[22]!`: Displays a generic error message, localized based on your language choice ([Chapter 3](03_language_localization_.md)). Looking at the language variables, message 22 is likely something like "The program has detected an error, please run the install script again!!!".
*   `set /p answer=!%lang%[23]! !%lang%[24]!`: As we saw in [Chapter 2](02_user_interface_and_input_.md), this prompts the user for input. Message 23 is "Do you want to run the script again?" and message 24 is "(y / n)". So, it asks the user if they want to retry.
*   `if /i "%answer%" neq "j" goto stop`: This checks the user's input (case-insensitive, `/i`). If the input is *not equal to* "j" (presumably meaning "no", based on the German 'ja'/'nein' source, despite the English prompt saying 'y'/'n'), the script jumps to the `:stop` label to exit.
*   `goto welcome`: If the user's input *was* "j" (or whatever the inconsistent check expects for "yes"), the script jumps back to the `:welcome` label at the very beginning. This effectively restarts the entire script, allowing the user to try again.

This structure provides a simple recovery mechanism: acknowledge the error, explain it generally, and give the user a choice to retry or quit.

## Use Case: Handling a Failed WinGet Installation

Let's look at the specific example mentioned in the concept details: checking for errors after trying to install WinGet itself. This happens in the `:winget` section if WinGet isn't initially found.

```batch
:winget
if exist "%winGet_Pe%" (
  rem ... WinGet found logic ...
) else (
  echo %rd_Co_f%WinGet not found, installing...%dt_Co%
  timeout /t 2 /nobreak
  %pws_e% %ExPy_Bs_Cd% "Invoke-WebRequest -Uri ... -OutFile C:\Users\%username%\WinGet.msixbundle"
  %pws_e% %ExPy_Bs_Cd% "Add-AppxPackage C:\Users\%username%\WinGet.msixbundle"
  if errorlevel neq 0 (
    echo Error_Code: "0x6001a2"
    Install.bat > log.txt 2>&1 || start cmd /k "type log.txt && pause"
    goto error
  )
  goto winget
)
```

*   `%pws_e% %ExPy_Bs_Cd% "Add-AppxPackage ..."`: This command attempts to install the downloaded WinGet package using PowerShell. After this command runs, `errorlevel` is set based on whether the installation succeeded or failed.
*   `if errorlevel neq 0 (...)`: This is the error check. If `Add-AppxPackage` failed (set a non-zero `errorlevel`), the code inside the parentheses runs.
    *   `echo Error_Code: "0x6001a2"`: Displays a specific error code. (Note: This specific code isn't from `errorlevel`, it's hardcoded, but it's part of the script's error reporting).
    *   `Install.bat > log.txt 2>&1 || start cmd /k "type log.txt && pause"`: This is a line added for potential debugging. It attempts to run the script *again* but redirects all its output (both standard output `>` and error output `2>&1`) to a file named `log.txt`. The `||` means "OR if the previous command failed (which it will, trying to re-run the script this way usually requires admin and might be recursive if not careful)", it then executes `start cmd /k "type log.txt && pause"`. This second part opens a new command prompt window (`start cmd /k`) to immediately display the contents of the `log.txt` file (`type log.txt`) and then waits for user input (`pause`). This is a way to capture and show verbose output from the script's run, which might contain clues about *why* the command failed.
    *   `goto error`: After attempting the logging/debugging step, the script jumps to the standard `:error` handling section we discussed, which asks the user if they want to retry the whole script.

If the `if errorlevel neq 0` check is false (meaning `Add-AppxPackage` succeeded), the script skips the parentheses and proceeds to `goto winget`, which loops back to re-check if WinGet exists. This time, the `if exist` check should pass, and the script continues with the requested action (installing VS Code or updating apps).

This shows how `errorlevel` is used to detect a specific failure point and trigger the script's error reporting and recovery flow.

## Under the Hood: The Error Flow

Let's visualize the flow when an error is detected:

```mermaid
sequenceDiagram
    participant Script
    participant Command
    participant Error Handling Section
    participant User
    participant Log File

    Script->>Command: Execute a task (e.g., Install WinGet)
    Command->>Script: Set errorlevel (0 for success, non-zero for failure)
    Script->>Script: Check if errorlevel is non-zero (if errorlevel neq 0)
    alt Error Detected
        Script->>Script: Display specific info (e.g., Error Code)
        Script->>Script: Attempt logging (optional, complex line)
        Script->>Error Handling Section: Jump to :error (goto error)
        Error Handling Section->>User: Display generic error message (echo !%lang%[22]!)
        Error Handling Section->>User: Ask to retry (set /p)
        User->>Error Handling Section: Provide answer (e.g., 'j' or 'n')
        Error Handling Section->>Error Handling Section: Evaluate user's answer (if /i "%answer%" ...)
        alt User chooses Retry
            Error Handling Section->>Script: Jump to :welcome (goto welcome)
            Note over Script: Restarting the script
        else User chooses Exit
            Error Handling Section->>Script: Jump to :stop (goto stop)
            Note over Script: Exiting the script
        end
    else No Error
        Script->>Script: Continue with next steps
    end
```

This diagram shows how the script uses the `errorlevel` value reported by a command to decide whether to proceed normally or divert the flow to the dedicated error handling section, which then interacts with the user to determine the next action.

## Conclusion

In this chapter, we explored how the `win-get_install_script` handles problems using **Error Handling**. We learned about the crucial `errorlevel` variable, which indicates whether the last command succeeded (0) or failed (non-zero). We saw how the `if errorlevel neq 0` pattern is used to detect failures and how `goto` is used to jump to the script's dedicated `:error` section. Finally, we examined the `:error` section itself, which informs the user about the problem, potentially provides specific details or logging, and offers the essential choice to retry running the script or exit.

Basic error handling using `errorlevel` is vital for making scripts more reliable and easier to troubleshoot, preventing them from crashing or misbehaving silently when something goes wrong.

This concludes our beginner-friendly tutorial series on the `win-get_install_script`. We've covered its core functions from package management to user interaction, localization, visual flair, flow control, and now, error handling. You now have a foundational understanding of how this Batch script works!

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/nikas17mc/win-get_install_script/blob/68c93ad94ee204a4c8af28432747d8d9aa891e39/Install.bat)</sup></sub>