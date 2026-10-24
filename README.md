# Paint Tool

A Windows desktop drawing application built with **C#**, **Windows Forms** and **.NET 8**.

## Features

- Freehand pencil and eraser tools.
- Circle, rectangle and straight-line drawing.
- Colour dialog and palette selection.
- Stack-based flood fill.
- Clear canvas and JPEG export.

## Run locally

Requires Windows and the .NET 8 SDK, or Visual Studio with the **.NET desktop development** workload.

```bash
git clone https://github.com/uvinN20/Paint-Tool.git
cd Paint-Tool
dotnet run --project "New folder (2)/WinFormsApp4/WinFormsApp4.csproj"
```

Alternatively, open `New folder (2)/WinFormsApp4.sln` in Visual Studio and run the application.

## Source guide

| File | Purpose |
| --- | --- |
| `New folder (2)/WinFormsApp4/Form1.cs` | Drawing tools, mouse events, fill algorithm and export |
| `New folder (2)/WinFormsApp4/Form1.Designer.cs` | Windows Forms control layout |
| `New folder (2)/WinFormsApp4/Program.cs` | Application entry point |
| `New folder (2)/WinFormsApp4/WinFormsApp4.csproj` | .NET 8 Windows project configuration |

## Project scope

An educational desktop graphics project. The current implementation does not include undo/redo or layered editing. Windows Forms requires Windows to run.
