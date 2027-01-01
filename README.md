# SimplePagination

[![NuGet](https://img.shields.io/nuget/v/Marinos33.SimplePagination.svg)](https://www.nuget.org/packages/Marinos33.SimplePagination)

A lightweight, efficient .NET pagination library that simplifies handling paginated data collections. 
SimplePagination provides a memory efficient extension methods for IQueryable and IEnumerable collections with robust handling of edge cases.

## Features

- Pagination support for both `IQueryable<T>` and `IEnumerable<T>` collections
- Asynchronous pagination support for Entity Framework Core queries
- Optimized performance for different collection types (arrays, lists, etc.)
- Robust parameter validation and normalization
- Clean, intuitive API with nullable parameters
- Multi-targeted for .NET 8.0 and .NET 10.0, each build using the most up-to-date compatible EF Core version for best performance

## Installation

With the .NET CLI:

```bash
dotnet add package Marinos33.SimplePagination
```

Or in the Package Manager Console of Visual Studio:

```powershell
Install-Package Marinos33.SimplePagination
```

## Usage

### Basic Usage
```csharp
using SimplePagination; 
using System.Collections.Generic;

// For IEnumerable collections
IEnumerable<Product> products = GetProducts(); 
var pagedProducts = products.ToPaginatedList(pageNumber: 1, pageSize: 10);

// For IQueryable (Entity Framework) with async support 
var pagedCustomers = await dbContext.Customers
.Where(c => c.IsActive)
.OrderBy(c => c.LastName)
.ToPaginatedListAsync(pageNumber: 2, pageSize: 25);
```

### PaginatedList Class

```csharp
public class PaginatedList<T>
    {
        public List<T> Items { get; }
        public int PageNumber { get; }
        public int PageSize { get; }
        public int TotalCount { get; }
        public int TotalPages => PageSize == 0 ? 0 : (int)Math.Ceiling((double)TotalCount / PageSize);
        public bool HasPreviousPage => PageNumber > 1;
        public bool HasNextPage => PageNumber < TotalPages;
    }
```


## Special Cases

- If `pageNumber` is null, it defaults to 1
- If `pageSize` is null or 0, all items will be returned in a single page
- If the requested page number exceeds the total pages, the last page is returned
- Empty source collections are handled gracefully

## Dependencies

- Microsoft.EntityFrameworkCore (for IQueryable extensions)
- .NET 8.0 or .NET 10.0

The package is multi-targeted: a project targeting `net8.0` pulls in EF Core 9.x, while a project targeting `net10.0` pulls in EF Core 10.x automatically, so each consumer gets the newest compatible EF Core build for its runtime.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.



