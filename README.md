# Azure Function to AWS Lambda

This repository contains a demo Azure Function written in C# that serves as a reference implementation for cloud function development. The function demonstrates HTTP-triggered serverless computing and can be used as a starting point for migration to AWS Lambda.

## Project Overview

This project features a simple HTTP-triggered Azure Function that calculates the factors of a given number. It showcases:

- HTTP triggers (GET and POST methods)
- Query parameter handling
- JSON response formatting
- Azure Functions runtime v2
- .NET Core 2.1 implementation

## Function Description

**FunctionDemo** is an HTTP-triggered function that:

1. Accepts an optional `value` query parameter (integer)
2. Defaults to the current year if no value is provided
3. Calculates all factors of the given number
4. Returns a JSON response with the value and its factors

### Example Usage

**Request:**
```bash
GET https://your-function-app.azurewebsites.net/api/FunctionDemo?value=12
```

**Response:**
```json
{
  "value": 12,
  "factors": [1, 2, 3, 4, 6, 12]
}
```

**Request (without parameter):**
```bash
GET https://your-function-app.azurewebsites.net/api/FunctionDemo
```

**Response:**
```json
{
  "value": 2025,
  "factors": [1, 3, 5, 9, 15, 25, 27, 45, 75, 81, 135, 225, 405, 675, 2025]
}
```

## Prerequisites

- [.NET Core 2.1 SDK](https://dotnet.microsoft.com/download/dotnet/2.1)
- [Azure Functions Core Tools](https://docs.microsoft.com/azure/azure-functions/functions-run-local)
- [Visual Studio Code](https://code.visualstudio.com/) (recommended)
- [Azure Functions extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) (optional)

## Local Development

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/e-gineering/azure-function-to-aws-lambda.git
   cd azure-function-to-aws-lambda
   ```

2. Restore dependencies:
   ```bash
   dotnet restore
   ```

3. Build the project:
   ```bash
   dotnet build
   ```

### Running Locally

Run the function locally using Azure Functions Core Tools:

```bash
func start
```

The function will be available at `http://localhost:7071/api/FunctionDemo`

Test it with curl:
```bash
curl "http://localhost:7071/api/FunctionDemo?value=20"
```

## Project Structure

```
.
├── FunctionDemo.cs          # Main function implementation
├── FunctionDemo.csproj      # Project configuration file
├── host.json                # Azure Functions host configuration
├── .gitignore              # Git ignore rules
├── .github/
│   └── workflows/
│       └── azure_function.yml   # CI/CD pipeline
└── .vscode/                # VS Code settings
```

## CI/CD Pipeline

The repository includes a GitHub Actions workflow (`.github/workflows/azure_function.yml`) that:

1. Triggers on pushes to the `master` branch
2. Sets up .NET Core 2.1
3. Restores dependencies
4. Builds the project in Release configuration
5. Publishes the function
6. Creates a deployment package (zip file)

## Configuration

### host.json

The `host.json` file configures the Azure Functions runtime:
- Version 2.0 runtime
- Application Insights integration with sampling enabled

### Function Settings

The function is configured with:
- **Authorization Level:** Anonymous (no API key required)
- **HTTP Methods:** GET and POST
- **Route:** Default (`/api/FunctionDemo`)

## Deployment

### Azure Deployment

To deploy to Azure:

1. Create an Azure Function App in the Azure Portal
2. Use the Azure Functions extension in VS Code, or
3. Use Azure CLI:
   ```bash
   az functionapp deployment source config-zip \
     -g <resource-group> \
     -n <function-app-name> \
     --src output/release.zip
   ```

### AWS Lambda Migration

To migrate this function to AWS Lambda, consider:

1. **Runtime:** Use .NET Core 2.1 or later Lambda runtime
2. **Handler:** Adapt the HTTP trigger to API Gateway event format
3. **Packages:** Replace Azure-specific packages with AWS Lambda packages
4. **Configuration:** Update to use Lambda environment variables and IAM roles

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is provided as-is for demonstration and educational purposes.

## Resources

- [Azure Functions Documentation](https://docs.microsoft.com/azure/azure-functions/)
- [AWS Lambda .NET Documentation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-csharp.html)
- [Migrating from Azure Functions to AWS Lambda](https://aws.amazon.com/blogs/compute/)
