# Installation


## Local Instance

**FasTnT** EPCIS repository can be setup on your local machine very easily.

### Prerequisites

FasTnT EPCIS relies on **.NET 6** and **SQL Server 2016** or newer.

### Setup

Setup FasTnT EPCIS repository is as easy as following these 2 steps:

1. Clone the solution or download the latest release code, and open a terminal on the root folder;
2. Start the repository with the command `$dotnet run -p src\FasTnT.Host\FasTnT.Host.csproj --urls "http://localhost:5102/" --ConnectionStrings:FasTnT.Database "{your connectionstring}"`;

That's it! You have a properly working EPCIS 1.2 repository running locally.

## Microsoft Azure

It is also simple to deploy the repository in the Microsoft Azure cloud, a [Terraform script](https://raw.githubusercontent.com/FasTnT/epcis-ef-core/main/.terraform/main.tf) was created in order to do so very easily

As of January 2022, you can run an instance of FasTnT EPCIS on Microsoft Azure cloud starting at around 18€ per month.

## Docker image

A Docker image is automatically generated at each release of the Repository.

It is possible to deploy an instance of FasTnT EPCIS repository using a ```docker-compose.yml``` file like this one:

```
services:
  epcis:
    image: ghcr.io/fastnt/epcis-ef-core/epcis:latest
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:80
      - ConnectionStrings:FasTnT.Database={{your connection string}}
    ports:
      - "5000:80"
    volumes:
      - ~/.aspnet/https:/root/.aspnet/https:ro
```

The running the ```docker-compose up``` command should install and run an EPCIS repository