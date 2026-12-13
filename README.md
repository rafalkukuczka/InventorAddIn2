# InventorAddIn2 – Autodesk Inventor add-in sample (VB.NET)

A minimal Autodesk Inventor add-in written in VB.NET. It shows the basic structure of an Inventor add-in: the `ApplicationAddInServer` entry point, registration, and wiring custom commands into the Inventor ribbon so repetitive CAD tasks can be automated.

## What's inside
- `StandardAddInServer` – activation / deactivation of the add-in
- Ribbon button with icons and a command handler
- `PartInfoService` and a small `InventorAddin2.Core` library (logging, abstractions)
- `.addin` manifest for registering the add-in with Inventor

## Requirements
- Autodesk Inventor (with the Inventor API / SDK installed)
- Visual Studio with .NET Framework support

## Learn more
- Step-by-step article: **[Autodesk Inventor add-in development](https://pkey.info/knowledge-base/autodesk-inventor-add-in-development/)**
- Need custom CAD automation? See **[Autodesk Inventor automation services by PKey](https://pkey.info/autodesk-inventor-automation-services/)**

---
Maintained by [Rafał Kukuczka](https://github.com/rafalkukuczka) · [PKey – C#/.NET software for industrial systems](https://pkey.info/)
