src/main/java/com/wellsfargo/fsb/portfoliomanager/
├── entity/
│   ├── FinancialAdvisor.java
│   ├── Client.java
│   ├── Portfolio.java
│   └── Security.java
└── Application.java

🚀 Features
Client Management - Create, update, and manage client information

Portfolio Tracking - Maintain detailed investment portfolios for each client

Security Management - Track stocks, bonds, and other securities with full transaction history

Financial Advisor Dashboard - Multi-advisor support with client assignment

Relational Data Model - Well-structured entity relationships with JPA/Hibernate

🏗️ System Architecture
Data Model Entities
FinancialAdvisor - System users managing client relationships

Client - Customer information and advisor associations

Portfolio - Investment container with client linkage

Security - Individual investment assets with transaction details

Database Relationships
One-to-Many: FinancialAdvisor → Clients

One-to-One: Client → Portfolio

One-to-Many: Portfolio → Securities

🛠️ Technology Stack
Backend: Spring Boot, Spring Data JPA

Database: Relational Database (H2/MySQL/PostgreSQL compatible)

ORM: Java Persistence API (JPA) with Hibernate

Build Tool: Maven

📋 Prerequisites
Java 8 or higher

Maven 3.6+

Relational Database (H2 for development)
