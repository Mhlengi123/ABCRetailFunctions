# ABC Retail Functions

An Azure Functions application built with **.NET 8 isolated worker** that exposes HTTP endpoints for Azure Storage operations used by the ABC Retail project.

## Capabilities

| Function | HTTP method | Route | Purpose |
|---|---|---|---|
| `StoreTableInfo` | POST | `/api/table` | Write customer/product data to Azure Table Storage |
| `WriteBlobStorage` | POST | `/api/blob?fileName=...` | Upload a request body to Blob Storage |
| `WriteQueueTransaction` | POST | `/api/queue` | Enqueue a transaction message |
| `ReadQueueTransactions` | GET | `/api/queue` | Peek at queue messages |
| `WriteAzureFile` | POST | `/api/file` | Write a text file to Azure Files |

## Technology

- .NET 8 and Azure Functions v4
- .NET isolated worker model
- Azure.Data.Tables
- Azure.Storage.Blobs
- Azure.Storage.Queues
- Azure.Storage.Files.Shares
- Application Insights worker telemetry

## Prerequisites

- .NET 8 SDK
- Azure Functions Core Tools v4
- Visual Studio 2022 with the Azure development workload (optional)
- Azurite for local storage emulation, or an Azure Storage account

## Local configuration

The repository's `local.settings.json` is a safe template. Set the storage connection string locally before calling the functions. Do not commit a real account key.

Using Azure Functions Core Tools, edit `local.settings.json` on your machine and set `AzureStorage:ConnectionString` to your development storage connection. For cloud deployment, add the equivalent setting under Function App → Configuration → Application settings.

The resource names are configurable through:

- `AzureStorage:TableName`
- `AzureStorage:BlobContainerName`
- `AzureStorage:QueueName`
- `AzureStorage:FileShareName`
- `AzureStorage:FileDirectoryName`

## Run

```bash
dotnet restore
func start
```

The local Functions host normally listens at `http://localhost:7071`.

## Example requests

```bash
curl -X POST http://localhost:7071/api/table \
  -H "Content-Type: application/json" \
  -d '{"partitionKey":"Product","name":"Wireless Mouse","price":249.99}'

curl -X POST "http://localhost:7071/api/blob?fileName=sample.jpg" \
  -H "Content-Type: image/jpeg" --data-binary "@sample.jpg"

curl -X POST http://localhost:7071/api/queue \
  -H "Content-Type: application/json" \
  -d '{"action":"Payment received","details":"Order #1042"}'

curl http://localhost:7071/api/queue

curl -X POST http://localhost:7071/api/file \
  -H "Content-Type: application/json" \
  -d '{"fileName":"function-log.txt","content":"Function ran successfully."}'
```

Confirm the request and response contracts in the corresponding function source files before integrating another client.

## Project layout

```
ABCRetailFunctions/
├── Functions/       # HTTP-triggered storage functions
├── Models/          # Request/entity models
├── Program.cs       # Isolated worker host and services
├── host.json        # Functions host configuration
└── local.settings.json
```

## Security notes

- Never commit Storage Account keys, Function keys or production connection strings.
- Rotate any Azure Storage key that has previously been committed to a public repository. Removing it from the latest file does not remove it from Git history.
- Restrict CORS to the actual client origins when browser clients are used.
- Protect production HTTP endpoints with the authentication/authorization strategy required by the deployment.
- Validate upload names, content types and sizes in the function implementation.

## Build

```bash
dotnet build
```

No build or automated test result is implied by this README.
