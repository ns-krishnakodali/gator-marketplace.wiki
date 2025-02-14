# Mock Data Generation for Products in the Marketplace Backend

## Overview
Generating mock product data is useful for testing APIs and developing features without requiring real data. This brief guide explains on how to generate mock product data and load it into your marketplace backend built with Gin.

## 1. Place the Script Inside the Scripts Package
Create a `scripts` package if it does not already exist and move the mock data generation script from `resources/scripts` into it.

## 2. Call the Function from Main
Modify your `main.go` file to call `GenerateMockProductsData(<numberOfProducts>)` from the `scripts` package once to populate the database with mock product data. Ensure that the generated mock product data is inserted into the database.

## 3. Start the Server
Run your Gin server:
```sh
go run main.go
```

## Conclusion
This guide covers how to organize and use the mock product data script effectively in your marketplace backend for testing purposes. 🚀

