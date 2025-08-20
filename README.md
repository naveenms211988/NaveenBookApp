# Library App

## Description
Library App is a library management system designed to manage books, authors, patrons, and loans. It provides a modular architecture with separate projects for core application logic, infrastructure, and a console-based user interface. The application is built using .NET 9.0.

## Project Structure
- **src/**
  - **Library.ApplicationCore/**
    - `Entities/`
      - `Author.cs`
      - `Book.cs`
      - `BookItem.cs`
      - `Loan.cs`
      - `Patron.cs`
    - `Enums/`
      - `EnumHelper.cs`
      - `LoanExtensionStatus.cs`
      - `LoanReturnStatus.cs`
      - `MembershipRenewalStatus.cs`
    - `Interfaces/`
      - `ILoanRepository.cs`
      - `ILoanService.cs`
      - `IPatronRepository.cs`
      - `IPatronService.cs`
    - `Services/`
      - `LoanService.cs`
      - `PatronService.cs`
    - `Library.ApplicationCore.csproj`
  - **Library.Console/**
    - `appSettings.json`
    - `CommonActions.cs`
    - `ConsoleApp.cs`
    - `ConsoleState.cs`
    - `Program.cs`
    - `Json/`
      - `Authors.json`
      - `BookItems.json`
      - `Books.json`
      - `Loans.json`
      - `Patrons.json`
    - `Library.Console.csproj`
  - **Library.Infrastructure/**
    - `Data/`
      - `JsonData.cs`
      - `JsonLoanRepository.cs`
      - `JsonPatronRepository.cs`
    - `Library.Infrastructure.csproj`
- **tests/**
  - **UnitTests/**
    - `LoanFactory.cs`
    - `PatronFactory.cs`
    - `ApplicationCore/`
      - `LoanService/`
        - `ExtendLoan.cs`
        - `ReturnLoan.cs`
      - `PatronService/`
        - `RenewMembership.cs`
    - `UnitTests.csproj`

## Key Classes and Interfaces
- **Entities**
  - `Author`: Represents an author in the library system.
  - `Book`: Represents a book in the library system.
  - `BookItem`: Represents a specific copy of a book.
  - `Loan`: Represents a loan of a book to a patron.
  - `Patron`: Represents a library patron.
- **Interfaces**
  - `ILoanRepository`: Interface for loan data access.
  - `ILoanService`: Interface for loan-related operations.
  - `IPatronRepository`: Interface for patron data access.
  - `IPatronService`: Interface for patron-related operations.
- **Services**
  - `LoanService`: Implements loan-related operations.
  - `PatronService`: Implements patron-related operations.

## Usage
### Prerequisites
- .NET 9.0 SDK

### Build and Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd LibraryApp
   ```
3. Build the solution:
   ```bash
   dotnet build
   ```
4. Run the console application:
   ```bash
   dotnet run --project src/Library.Console
   ```

### Testing
Run the unit tests to ensure the application logic is working as expected:
```bash
dotnet test tests/UnitTests
```

## License
This project is licensed under the MIT License. See the LICENSE file for details.