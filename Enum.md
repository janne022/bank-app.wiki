# Enum.cs

A class to hold all enums for the program, that are used by all classes. 

## Design

### AccountStatus 
Represents the state of an account: Unlocked or Locked.

### Align 
Defines vertical alignment options for UI components: Top, Middle, Bottom.

### AsciiType
Specifies the ASCII art source type: File or String.

### ColourFG/ColourBG
Defines available foreground and background console colours. Includes base and bright variants (e.g., Blue, BlueBright).

### OrderBy
Determines ordering direction when iterating through grids and layouts: Row or Column.

### InputFieldType
Specifies the input mode for text fields: Normal, Number, or Password.

### PageType
Lists all available pages in the UI navigation system (e.g., Login Page, Admin Dashboard, Loan Confirm Page, etc.).

### LayoutBorder
Defines border styles for UI panels: None, Ascii, Square, Rounded, Heavy, Double.

### Justify
Defines horizontal justification of elements within a container: Start, Center, End.

### TextAlign
Text alignment options: Left, Center, Right.

### TransferStatus
Represents the state of a money transfer: Pending, Completed, Failed.

### UserType
User roles in the system: Admin or Client.

### UpOrDown
Used for directional control or UI movement: Up, Down.

### Currency
Supported currencies in the system.
Includes major world currencies and a custom one:
SEK (base), USD, EUR, GBP, JPY, AUD, CAD, CHF, CNY, NZD, and SLC (Slava Coin).

### Status
General active state indicator: Active or Closed.

### TransactionType
Defines transaction categories:
Deposit, Withdrawal, LoanInterest, LoanDisbursement, LoanRepayment.

### AccountType
Specifies the type of account:
CheckingAcc, SavingsAcc, or LoanAcc.


