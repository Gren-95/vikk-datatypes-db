# SQL Homework for Vikk

A school project: a normalized MySQL schema for a taxi service, with sample data and an ER diagram.

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![phpMyAdmin](https://img.shields.io/badge/phpMyAdmin-6C78AF?logo=phpmyadmin&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-FF3670?logo=mermaid&logoColor=white)

![phpMyAdmin showing the eight tables of the taxi database after importing dump.sql](docs/screenshots/phpmyadmin-tables.png)

## Screenshots

The hero image above shows the eight tables of the taxi schema after importing `dump.sql`, in phpMyAdmin.

![Structure of the orders table in phpMyAdmin](docs/screenshots/orders-table-structure.png)

The `orders` table: column types, UNSIGNED keys, the status ENUM and the comments explaining each type choice.

## Schema Diagram

The ER diagram from `schema.mmd`, rendered by GitHub:

```mermaid
erDiagram
    DRIVERS {
        int id PK "Unikaalne identifikaator iga juhi jaoks"
        string name "Juhi nimi"
        string license_number "Unikaalne litsentsinumber"
        string phone_number "Telefoninumber"
        string email "E-posti aadress"
        date hire_date "Tööle asumise kuupäev"
    }

    VEHICLE_MAKES {
        int id PK "Unikaalne identifikaator iga sõiduki marki jaoks"
        string make "Sõiduki mark"
    }

    VEHICLE_MODELS {
        int id PK "Unikaalne identifikaator iga sõiduki mudeli jaoks"
        string model "Sõiduki mudel"
        int make_id FK "Võõrvõti, mis viitab sõiduki margile"
    }

    VEHICLES {
        int id PK "Unikaalne identifikaator iga sõiduki jaoks"
        int driver_id FK "Võõrvõti, mis viitab juhile"
        int make_id FK "Võõrvõti, mis viitab sõiduki margile"
        int model_id FK "Võõrvõti, mis viitab sõiduki mudelile"
        year year "Tootmisaasta"
        string license_plate "Sõiduki registreerimisnumber"
    }

    ORDERS {
        int id PK "Unikaalne identifikaator iga tellimuse jaoks"
        int customer_id FK "Võõrvõti, mis viitab kliendile"
        int vehicle_id FK "Võõrvõti, mis viitab sõidukile"
        datetime order_date "Tellimuse kuupäev ja kellaaeg"
        string pickup_location "Korjamise asukoht"
        string dropoff_location "Kohaletoimetamise asukoht"
        enum status "Tellimuse olek"
    }

    CLIENT_FEEDBACK {
        int id PK "Unikaalne identifikaator iga tagasiside jaoks"
        int order_id FK "Võõrvõti, mis viitab tellimusele"
        text feedback "Tagasiside tekst"
        datetime created_at "Tagasiside loomise ajamärk"
    }

    RATINGS {
        int id PK "Unikaalne identifikaator iga hinnangu jaoks"
        int order_id FK "Võõrvõti, mis viitab tellimusele"
        int rating "Hinnangu väärtus"
        datetime created_at "Hinnangu loomise ajamärk"
    }

    ROUTE {
        int id PK "Unikaalne identifikaator iga marsruudi jaoks"
        int order_id FK "Võõrvõti, mis viitab tellimusele"
        text route_description "Marsruudi kirjeldus"
        decimal distance "Marsruudi kaugus"
        int estimated_time "Hinnanguline aeg minutites"
    }

    %% Relationships
    DRIVERS ||--o{ VEHICLES : "omab"
    VEHICLE_MAKES ||--o{ VEHICLE_MODELS : "omab"
    VEHICLE_MODELS ||--o{ VEHICLES : "kasutatakse"
    VEHICLES ||--o{ ORDERS : "kasutatakse"
    ORDERS ||--o{ CLIENT_FEEDBACK : "saab"
    ORDERS ||--o{ RATINGS : "hinnatakse"
    ORDERS ||--o{ ROUTE : "moodustab"
```

## Running It Locally

`compose.yml` starts MySQL 5.7 and phpMyAdmin. The compose file does not load `dump.sql` by itself, so import it once the database is up:

```bash
docker compose -f compose.yml up -d
docker compose exec -T db mysql -uroot -proot_password my_database < dump.sql
```

Then open phpMyAdmin at http://localhost:8080 (it logs in as `root` automatically). Stop and remove everything with `docker compose down -v`.

## Project Overview

This project focuses on designing a database for a taxi system application. The database schema is structured to manage various entities involved in the taxi service, including drivers, vehicles, orders, client feedback, ratings, and routes.

## Database Schema

The following entities are included in the database schema:

- **DRIVERS**: Contains information about taxi drivers, including their unique identifier, name, license number, phone number, email, and hire date.
  
- **VEHICLES**: Stores details about the vehicles used in the taxi service, including a unique identifier, driver association, make, model, manufacturing year, and license plate number.
  
- **VEHICLE_MAKES**: Contains unique identifiers and names for vehicle makes, allowing for better normalization of vehicle data.
  
- **VEHICLE_MODELS**: Contains unique identifiers, names for vehicle models, and foreign keys linking to the corresponding vehicle make.
  
- **ORDERS**: Represents customer orders, linking to clients and vehicles, and includes order date, pickup and dropoff locations, and order status.
  
- **CLIENT_FEEDBACK**: Captures feedback from clients regarding their orders, including the feedback text and creation timestamp.
  
- **RATINGS**: Records ratings given by clients for their orders, including the rating value and creation timestamp.
  
- **ROUTE**: Describes the routes taken for each order, including a description, distance, and estimated time.

## Relationships

The relationships between the entities are defined as follows:

- A driver can own multiple vehicles.
- A vehicle can be used for multiple orders.
- An order can receive multiple pieces of client feedback and ratings.
- An order can have a defined route.
- A vehicle make can have multiple models associated with it.
- Each vehicle now references a make and a model through foreign keys, improving data integrity and organization.

## Usage

To use this database schema, you can implement it in your SQL database management system of choice. The schema can be modified or extended based on additional requirements or features you wish to implement in the taxi system application.

## Conclusion

This database design provides a solid foundation for managing a taxi service's operations, ensuring efficient data handling and retrieval for various functionalities within the application.
