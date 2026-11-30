# Blazor Server DataGrid - ComboBox Editing for Foreign Key Column

## Overview

This sample demonstrates how to edit a foreign key column in a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) by rendering a ComboBox editor for the related lookup field. The implementation uses an order collection as the primary grid data source and an employee collection as the lookup source for the foreign key relationship. During editing, users can select employee values through a ComboBox while the grid preserves the corresponding employee identifier in the underlying data model. This approach improves usability by presenting descriptive values instead of requiring users to work directly with numeric foreign key values.

## Features

- Uses the `Syncfusion.Blazor.Grids` namespace to render the DataGrid.
- Defines an `Order` model with the following fields:
  - `OrderID`
  - `EmployeeID`
  - `OrderDate`
  - `Freight`
- Defines an `EmployeeData` model with:
  - `EmployeeID`
  - `FirstName`
- Demonstrates editing of a foreign key field through a ComboBox-based editor.
- Uses a separate employee collection as the lookup source for employee names.
- Allows users to edit foreign key values through user-friendly text selections while maintaining the underlying relationship field.
- Generates sample data directly within `Pages/Index.razor` for demonstration purposes.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`EditComboBoxwithForeignKey.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `EditComboBoxwithForeignKey.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

`Pages/Home.razor` — contains the DataGrid implementation, sample data generation logic, foreign key editing configuration, and the `Order` and `EmployeeData` model definitions.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to DataGrid foreign key columns, visit https://help.syncfusion.com/grid-sdk/blazor/data-grid/foreignkey-column

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
