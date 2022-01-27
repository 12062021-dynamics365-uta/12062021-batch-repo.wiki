# P2 - Store Application

You are in charge of building a Dynamics365 Model-Driven Store Application.

## Presentation

- you will be presenting on February 11th, 2022
- you are expected to present at least the MVP requirements

## Technology Stack

- Dynamics365 Model-Driven App
- Dataverse

## Minimum Viable Product (MVP)

- P3?Customer can navigate to the web page.
- P3?Customer can register a new account (with names, address, date of birth, phone number, email, profile image, username, password)
- P3?Customer can log in using the username and password created at registration
- The app will have admin and customer access levels.
- The application will "Standard Business Rules" best practices.

***

### Admin Access functionality
* add product
* edit price, description, related products, product hierarchy, image, 
* create product catalog
* access all customer information to add, edit, or delete all fields. 

***
### Customer Access Functionality
* 
- a user should be able to view a list of store locations and select one
- a customer should be able to view available products to purchase at that store
- a customer should be able to purchase at least 1 product
- a customer should be able to view their past purchases
- a customer should be able to view past purchases of a store
- a solution containing 4 projects (Client(FE), Domain(Business Layer), Storage(Repository Layer), Testing) should be implemented
- test coverage of at least 30% should be implemented (__10pts__)
- data storage using a DB with ADO.NET should be implemented (__10pts__)
- runtime monitoring with logging should be implemented (__10pts__)

## Requirements

The application is anchored around the objects: Customer, Product, Order, Store.

### customer

- must be able to view past purchases
- must be able to view available store locations
- must be able to purchase 1 or more products 
- must be able to view current cart
- must be able to checkout
- must be able to cancel a purchase

### product

- must have a name, price, and description

### order

- must be able to compute its total cost
- must be able to contain at least 1 product
- must be able to limit its content to no more than 50 items
- must be able to limit its total cost to no more than $500

### store

- must be able to view past sales
- must be able to view sales by store location
- [stretch goal] must be able to manage product inventory (add, edit, delete any product)

## Architecture

- StoreApplication (solution - _sln_ template)
  + Client (executable - _console_ template)
  + Domain (library - _classlib_ template)
  + Storage (library - _classlib_ template)
  + Testing (unit testing - _xunit_ template)

