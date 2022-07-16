# Create a new ksqlDB.RestApi.Client service project

### Prerequisites
- Visual Studio 2022
- .NET 5.0 or higher

1. create a new solution and worker service project
```bash
mkdir ksqlDB.RestApi.Client.Sensors
cd ksqlDB.RestApi.Client.Sensors

dotnet new sln -n SensorsStreamProcessor
dotnet new worker -n ksqlDB.RestApi.Client.Sensors
dotnet sln add ksqlDB.RestApi.Client.Sensors

./SensorsStreamProcessor.sln
```