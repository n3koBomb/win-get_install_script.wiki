# Chapter 3: Language Localization

Welcome back! In [Chapter 1: Package Management (WinGet)](01_package_management__winget__.md), we saw how the script uses WinGet to handle software installations and updates. In [Chapter 2: User Interface and Input](02_user_interface_and_input_.md), we learned how the script talks to you using `echo` and listens for your choices using `choice` and `set /p`.

But what if you prefer to read messages in a language other than English? This is where **Language Localization** comes in!

## What Problem Are We Solving?

Imagine you download a helpful script, but all the messages, menus, and questions are in a language you don't understand. That script isn't very useful to you!

Our `win-get_install_script` aims to be accessible to a wider audience. To do this, it needs to display messages in different languages based on the user's preference. This is the core idea of localization: adapting software (or a script, in this case) to a specific locale or language.

Think of it like having a built-in phrasebook or a menu at a restaurant that offers descriptions in several languages. The script needs a way to store all its important messages in different languages and then pick the right language when it talks to you.

## Key Concepts: Speaking Your Language

The script achieves language localization through a few simple steps:

1.  **Storing Messages:** It keeps lists of messages for each supported language.
2.  **Asking Your Preference:** It asks you which language you'd like to use at the very beginning.
3.  **Displaying the Right Message:** It uses your choice to pick the correct message from its stored lists whenever it needs to show you something.

Let's look at how the script does this using Batch scripting features.

### Storing Messages in Variables

At the very beginning of the script, you'll find blocks of code that look like this:

```batch
REM Deutsch
set "D[1]=Hallo!"
set "D[2]=Das ist mein Installation-Script"
rem ... many more D[...] lines ...

REM English
set "E[1]=Hello!"
set "E[2]=This is my installation script"
rem ... many more E[...] lines ...

rem Russisch
set "R[1]=Привет!"
set "R[2]=Это мой скрипт установки"
rem ... many more R[...] lines ...

rem ... and so on for Japanese and Indonesian ...
```

*   `REM Deutsch`: This is just a comment indicating that the following lines are for the German language.
*   `set "D[1]=Hello!"`: This is the key part. It creates a variable named `D[1]` and stores the German translation for message number 1 ("Hallo!") inside it.
*   Similarly, `set "E[1]=Hello!"` creates a variable `E[1]` for the English translation, `set "R[1]=Привет!"` for the Russian translation `R[1]`, and so on.

Each important message the script needs to display (like the welcome message, menu options, success messages, errors) is assigned a number (e.g., 1, 2, 3, ...). Then, for each language (D, E, R, J, I), the script defines a variable using that language letter and the message number, storing the translation.

### Asking Your Preference with `set /p`

Right after defining all the language messages, the script needs to know which language *you* want to use. It does this by asking you directly:

```batch
set /p lang=D-Sprache;E-Language;R-Язык;J-言語;I-Bahasa (D, E, R, J, I)^>
```

*   `set /p lang=...`: As we saw in [Chapter 2](02_user_interface_and_input_.md), `set /p` displays a prompt and waits for you to type something and press Enter.
*   `lang`: The input you type is stored in a variable named `lang`.
*   `D-Sprache;...`: This is the prompt text itself, showing you the options and what to type for each language (D for Deutsch, E for English, etc.). The `^>` at the end simply adds a `>` symbol to make the prompt look like a command prompt.

If you type `E` and press Enter, the `lang` variable will now hold the value `E`. If you type `D`, `lang` will hold `D`, and so on. This single variable, `lang`, is the key to selecting the correct language throughout the script.

*Note: There's also a `chcp` command right after this that changes the console's character encoding. This is important for correctly displaying characters in different languages, especially languages like Japanese.*

### Displaying the Right Message with `!%lang%[...]!`

Now for the clever part! When the script needs to display a message, it doesn't hardcode the English text (or any single language). Instead, it uses a special syntax that tells Batch: "Look at the `lang` variable to know which language to use, and then get the message with *this* number from that language."

Here's an example from the main menu section (`:sR`):

```batch
echo !%lang%[1]!
echo ---------------------------------------------------------------------------------------------------------------------------
echo !%lang%[2]!
echo !%lang%[3]!
rem ... more menu items ...
```

Let's break down `!%lang%[1]!`:

*   `%lang%`: This gets the *value* currently stored in the `lang` variable (which you chose earlier). If you chose English, `%lang%` becomes `E`. If you chose German, `%lang%` becomes `D`.
*   `%lang%[1]`: This part constructs the *name* of the variable holding the message. If `%lang%` is `E`, this becomes `E[1]`. If `%lang%` is `D`, this becomes `D[1]`.
*   `!variable_name!`: The exclamation marks around the variable name (`!E[1]!`, `!D[1]!`, etc.) tell Batch to look up the *value* stored in the variable *named* `E[1]` or `D[1]` *at the time this line is executed*. This requires `setlocal enabledelayedexpansion` at the start of the script, which you can see in the full code.

So, when the script executes `echo !%lang%[1]!`:

*   If `lang` is `E`, it becomes `echo !E[1]!`, and the script displays "Hello!".
*   If `lang` is `D`, it becomes `echo !D[1]!`, and the script displays "Hallo!".
*   If `lang` is `R`, it becomes `echo !R[1]!`, and the script displays "Привет!".

The same logic applies to all other numbered messages used throughout the script, like `!%lang%[4]!` for the first menu option, `!%lang%[9]!` for the exit message, and so on.

## How it Solves the Use Case (Displaying a Menu)

Let's trace how localization works when the script displays the main menu:

1.  **Script starts:** It defines all the language-specific variables (`D[...]`, `E[...]`, etc.).
2.  **Language Selection:** It prompts the user with `set /p lang=...`.
3.  **User Enters Choice:** The user types a letter (e.g., `E`) and presses Enter. The `lang` variable is set to `E`.
4.  **Display Welcome:** The script reaches `echo !%lang%[1]!`. Since `lang` is `E`, this resolves to `echo !E[1]!`. The value of `E[1]` ("Hello!") is retrieved and displayed.
5.  **Display Script Title:** The script reaches `echo !%lang%[2]!`. Since `lang` is `E`, this resolves to `echo !E[2]!`. The value of `E[2]` ("This is my installation script") is retrieved and displayed.
6.  **Display Menu Intro:** The script reaches `echo !%lang%[3]!`. Since `lang` is `E`, this resolves to `echo !E[3]!`. The value of `E[3]` ("Select below which one you want to run.") is retrieved and displayed.
7.  **Display Menu Options:** For each menu option, like option 1, the script uses `echo %gr_Co_f%[1]%dt_Co% - !%lang%[4]!`. Since `lang` is `E`, `!%lang%[4]!` resolves to `!E[4]!`, retrieving and displaying "Install VS Code with extensions". (The color codes `%gr_Co_f%` and `%dt_Co%` just format the `[1]` part, as we'll see in [Chapter 4](04_ascii_art_display_.md)).

This process repeats for every message the script displays. By changing the initial value of the `lang` variable, you change which set of translations the script uses for *all* subsequent messages.

## Under the Hood: The Localization Flow

Here's a simplified view of how the language selection impacts message display:

```mermaid
sequenceDiagram
    participant User
    participant Script
    participant Language Variables
    participant Console

    Script->>User: Prompt for language (using set /p)
    User->>Script: Enter language choice (e.g., 'E')
    Script->>Script: Set 'lang' variable to user's choice
    Script->>Script: Needs to display message #1
    Script->>Language Variables: Look up value of !%lang%[1]! (e.g., !E[1]!)
    Language Variables-->>Script: Return value (e.g., "Hello!")
    Script->>Console: Display retrieved message (using echo)
    Note over Script: This happens for every message
```

This diagram shows how the user's single input determines which message is retrieved from the stored variables every time the script needs to communicate.

## Conclusion

In this chapter, we learned how the `win-get_install_script` provides **Language Localization**. We saw how it stores messages for different languages in numbered variables (like `D[1]`, `E[1]`, etc.), asks the user for their preferred language using `set /p` (storing it in the `lang` variable), and then dynamically selects and displays the correct translation for each message using the syntax `!%lang%[message_number]!`.

This simple yet effective technique makes the script much more user-friendly by allowing it to communicate in German, English, Russian, Japanese, or Indonesian, breaking down language barriers.

In the next chapter, we'll switch gears and explore something purely visual: how the script uses **ASCII Art Display** to add a bit of personality and style to the command prompt window.

[Chapter 4: ASCII Art Display](04_ascii_art_display_.md)