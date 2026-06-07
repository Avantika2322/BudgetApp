# BudgetApp

BudgetApp is an iOS application that helps users manage budgets across different categories and track their spending through transactions. The app allows users to create budget categories, assign a total budget amount, and record multiple transactions within each category to monitor expenses effectively.

## Features

* Create and manage budget categories.
* Assign a total budget amount to each category.
* Add multiple transactions under a budget category.
* View transaction details for each category.
* Track total spent amount and remaining budget.
* Delete budget categories and transactions.
* Persistent local storage using Core Data.

## Architecture

The application follows the **MVC (Model-View-Controller)** architecture pattern to maintain a clear separation of concerns and improve code organization.

## Technologies Used

* **UIKit** – For building the primary user interface.
* **SwiftUI** – Integrated where modern SwiftUI components are beneficial.
* **Core Data** – For local data persistence and relationship management.
* **Swift** – Primary programming language.

## Data Model

### Budget Category

Represents a budget allocation for a specific purpose.

Attributes:

* Name
* Budget Amount

### Transaction

Represents an expense within a budget category.

Attributes:

* Transaction Name
* Amount

### Relationship

```text
BudgetCategory (1) ---------> (Many) Transactions
```

Each budget category can contain multiple transactions, enabling users to track spending against a predefined budget.

## Screens

### Budget Categories Screen

* View all budget categories.
* Add new categories.
* Delete existing categories.

### Budget Detail Screen

* View category details.
* Display all transactions for the selected category.
* View total spent amount.
* View remaining budget.
* Add new transactions.

## Core Data

Core Data is used to:

* Store budget categories.
* Store transactions.
* Manage relationships between categories and transactions.
* Persist user data across app launches.

## Learning Highlights

This project demonstrates:

* Core Data integration with UIKit.
* One-to-many relationships in Core Data.
* NSFetchedResultsController for dynamic data updates.
* Navigation between screens using UINavigationController.
* MVC architecture implementation.
* Combining UIKit and SwiftUI within the same application.

## Future Enhancements

* Budget progress indicators.
* Charts and analytics.
* Expense filtering and search.
* Monthly budget reports.
* Export transaction history.

## Requirements

* iOS 15.0+
* Xcode 15+
* Swift 5+
