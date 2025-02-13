# Mock Data Generation for Products in the Marketplace Backend

## Overview
Generating mock product data is useful for testing APIs and developing features without requiring real data. This guide explains how to generate mock product data and load it into your marketplace backend built with Gin.

## 1. Place the Script Inside the Scripts Package
Create a `scripts` package if it does not already exist and place the mock data generation script inside it.

## 2. Modify the Database
Ensure that the generated mock product data is inserted into the database. Modify the script to establish a database connection and insert mock products into the relevant table.

## 3. Call the Function from Main
Modify your `main.go` file to call `GenerateMockProductsData()` from the `scripts` package once to populate the database with mock product data.

## 4. Start the Server
Run your Gin server:
```sh
go run main.go
```
Now, access your mock product data at:
```
http://localhost:8080/products
```

## Conclusion
This guide covers how to organize and use the mock product data script effectively in your marketplace backend for testing purposes. 🚀

