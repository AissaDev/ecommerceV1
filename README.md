# ecommerceV1 — Java e-commerce domain model prototype

A small Java source-code prototype exploring domain objects for an e-commerce application. The repository contains a Spring-style home controller and Java model classes for products, categories, customers, users, roles, shopping carts, orders and order lines.

It is relevant as a learning sample for developers exploring **Java e-commerce domain modeling, product catalog entities, customer/order relationships and object-oriented application structure**.

## Current source structure

The Java sources are under EcommerceV1/src/main/java/net/sid/ecommerce/:

- HomeController: maps the root GET route and returns the home view with a formatted server timestamp.
- entities/Produit: product fields such as designation, description, price, quantity, selection flag, photo and category reference.
- entities/Categorie: category name, description and photo metadata.
- entities/Client: customer contact fields and associated orders.
- entities/Commande and LigneCommande: order and order-line model concepts.
- entities/User and Role: basic user and role model concepts.
- entities/Panier: currently an empty placeholder class.

## Important implementation status

The repository currently contains only a small set of Java source files. A Maven or Gradle build descriptor was not found at the repository root or in the inspected source tree. Several classes are plain Java objects rather than fully configured JPA entities, and the repository does not currently demonstrate a complete product CRUD API, checkout flow, payment integration or production-ready authentication.

## Getting started

Review the source under EcommerceV1/src/main/java/. A reproducible build requires the missing project/build configuration and any dependencies referenced by the controller. No build command is advertised here because the repository does not currently include a Maven or Gradle wrapper or build descriptor.

## Scope

Treat this repository as an early e-commerce Java modeling exercise, not as a deployable online store. The README intentionally documents only what is visible in the current source tree.

<!-- search-discovery-summary -->
