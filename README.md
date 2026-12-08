# Blazor RichTextEditor EditForm Validation

A Blazor sample that demonstrates validating Rich Text Editor content using `EditForm` and data annotation attributes.

## Overview

This sample shows how to integrate the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) with `EditForm` to validate user-entered content. The example uses data annotation attributes on the model so the editor content is validated like other form fields and validation messages are displayed.

## Features

- **EditForm integration** - Demonstrates how to integrate the Rich Text Editor within a Blazor EditForm for seamless form processing.
- **Built-in validation support** - Enables validation of Rich Text Editor content using Blazor form validation mechanisms.
- **Data annotations validation** - Utilizes standard validation attributes such as `Required`, `StringLength`, and custom validation rules to validate editor content.
- **Form submission workflow** - Shows how to validate Rich Text Editor input before processing form submissions.
- **User input validation** - Prevents incomplete or invalid content from being submitted through the form.
- **Real-time validation feedback** - Displays validation messages to help users correct input errors quickly.
- **Model binding support** - Binds Rich Text Editor content directly to form models for efficient data handling.
- **Enhanced user experience** - Combines rich content editing with robust validation to ensure data quality and consistency.
- **Syncfusion Rich Text Editor integration** - Showcases how the Syncfusion Blazor Rich Text Editor works with Blazor EditForm and validation frameworks.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`EditFormValidation.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `EditFormValidation.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Edit content in the Rich Text Editor inside the `EditForm`, then submit. Validation attributes on the model control whether submission succeeds and display messages when invalid.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds.
- Confirm `EditForm` and model bindings are set correctly if validation messages do not appear.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/getting-started-with-server-app)

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/blazor-components/blazor-rich-text-editor) page.
