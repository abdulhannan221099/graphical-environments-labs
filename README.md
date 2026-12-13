# Graphical Environments Labs

Two small C# Windows Forms apps: a typing game driven by keyboard and timer events, and a text-file editor that validates numeric input before saving.

**[Download the Visual Studio projects](Graphical-Environments-Labs.zip)** · C# · Windows Forms · .NET Framework 4.8

## Run on Windows

1. Download the ZIP, select **Extract All**, and open `Programming3_Labs.sln` in desktop Visual Studio.
2. If Visual Studio cannot load the projects, check that **.NET desktop development** and the **.NET Framework 4.8 targeting pack** are installed.
3. In Solution Explorer, right-click the app you want, choose **Set as Startup Project**, and press **F5**.

| Project | Try this |
| --- | --- |
| **Lab 2 · Falling Letters** | Press **Start**, then type a falling letter. A hit earns 1 point, a wrong letter costs 1, and a miss costs 5. The timer speeds up after every five successful matches. A score below zero ends the round. |
| **Lab 3 · Numerical Data Editor** | Open `TestData/numbers.txt`, edit a value, save to a new name, then reopen it. Try `TestData/invalid-numbers.txt` to see the validation message. Use a decimal point, such as `3.14`. |

## What changed in this revision

The numerical editor now resolves unsaved edits **before** reading the selected file. Reopening the same file after saving no longer reads its old contents first. The game behavior is unchanged.

## Verification

Both apps compiled against the .NET Framework 4.8 reference assemblies. All 16 portable scoring and numeric-file checks passed. The automated Windows smoke test covers the actual forms, scoring, and grid editing by calling the app methods; it does not operate the native file dialogs.

To check the revised dialog flow, use a disposable copy of the sample file. Edit a value, open that same file again, choose **Yes** to save, and save to the original sample copy. The edited value should remain visible after reopening.

## Scope

These are two AI-assisted coursework exercises, packaged with synthetic sample data. This public copy does not include Lab 1, personal records, or submission information.
