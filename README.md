# GraphQL Service with Spring Boot

A Spring Boot application implementing a GraphQL API for managing bank accounts and transactions.

## Features

- GraphQL API for bank account management
- Account creation and querying
- Transaction management (deposits and withdrawals)
- Statistics calculation (account balances, transaction summaries)
- H2 in-memory database
- GraphiQL interface for testing queries

## Technologies

- **Spring Boot 3.5.7**
- **Spring GraphQL**
- **Spring Data JPA**
- **H2 Database**
- **Lombok**
- **Java 17**

## Installation

1. Clone the repository
2. Ensure you have Java 17+ and Maven installed
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Access the GraphiQL interface at: `http://localhost:8082/graphiql`
5. Access H2 console at: `http://localhost:8082/h2-console`

## Project Structure

```
src/main/java/com/example/banqueservice/
├── controllers/
│   └── CompteControllerGraphQL.java    # GraphQL controller
├── entities/
│   ├── Compte.java                      # Account entity
│   └── Transaction.java                 # Transaction entity
├── repositories/
│   ├── CompteRepository.java            # Account repository
│   └── TransactionRepository.java       # Transaction repository
├── dto/
│   ├── Stats.java                       # Statistics DTO
│   ├── TransactionRequest.java          # Transaction request DTO
│   └── TransactionStats.java            # Transaction statistics DTO
├── enums/
│   ├── TypeCompte.java                  # Account type enum
│   └── TypeTransaction.java             # Transaction type enum
└── GraphQLExceptionHandler.java         # Exception handler

src/main/resources/
├── application.properties               # Application configuration
└── graphql/
    └── schema.graphqls                  # GraphQL schema definition
```

## GraphQL Schema

The API provides the following operations:

### Queries

- `allComptes`: Get all accounts
- `compteById(id)`: Get account by ID
- `totalSolde`: Get account statistics (count, sum, average)
- `allTransactions`: Get all transactions
- `compteTransactions(id)`: Get transactions for a specific account
- `transactionStats`: Get transaction statistics

### Mutations

- `saveCompte(compte)`: Create or update an account
- `addTransaction(transaction)`: Add a new transaction

## Example Queries

```graphql
# Get all accounts
query {
  allComptes {
    id
    solde
    type
    dateCreation
  }
}

# Get account statistics
query {
  totalSolde {
    count
    sum
    average
  }
}

# Create an account
mutation {
  saveCompte(
    compte: { solde: 1000.0, dateCreation: "2024-01-01", type: COURANT }
  ) {
    id
    solde
  }
}
```
