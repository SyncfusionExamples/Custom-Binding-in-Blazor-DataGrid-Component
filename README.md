# Custom Binding in Blazor DataGrid Component

A comprehensive example demonstrating how to implement custom data binding with the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component. This sample shows how to bind custom data sources while leveraging advanced features like paging, sorting, filtering, grouping, aggregates, and inline editing.

## Overview

This project demonstrates the implementation of a custom `DataAdaptor` to manage data operations in the Blazor DataGrid. Instead of relying on built-in data sources, custom binding allows you to define exactly how the grid handles data manipulation, enabling you to:

- Implement your own data retrieval logic
- Apply server-side paging, sorting, and filtering
- Handle custom business rules and validations
- Integrate with external APIs or complex backend systems
- Optimize performance with selective data loading

The sample includes a working example with order data that showcases all these capabilities in action.

## Features

- **Custom Data Binding** - Implement `DataAdaptor` to control data operations
- **Paging** - Server-side pagination with configurable page sizes
- **Sorting** - Multi-column sorting support
- **Filtering** - Excel-style filtering with custom filter operations
- **Grouping** - Group data by any column with aggregates
- **Aggregates** - Sum, average, and custom aggregate calculations
- **Inline Editing** - Add, edit, and delete records with edit toolbar
- **DataManager Integration** - Fully integrated with Blazor DataManager

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Custom_binding.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Custom_binding.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/grid-sdk/blazor/data-grid/connecting-to-adaptors/custom-adaptor

**Online example**: https://blazor.syncfusion.com/demos/datagrid/custom-binding?theme=fluent2
