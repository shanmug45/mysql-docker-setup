# MySQL Docker Setup with Sample Database

This Docker Compose setup creates a MySQL 8.0 database server with the `classicmodels` sample database preloaded. The classicmodels database is from [MySQL Tutorial](https://www.mysqltutorial.org/getting-started-with-mysql/mysql-sample-database/) and contains data about a retailer of scale models of classic cars.

## Database Schema

The classicmodels database includes the following tables:
- **customers** - stores customer data
- **products** - stores a list of scale model cars
- **productlines** - stores a list of product lines
- **orders** - stores sales orders placed by customers
- **orderdetails** - stores sales order line items for each order
- **payments** - stores payments made by customers
- **employees** - stores employee information and organizational structure
- **offices** - stores sales office data

## Prerequisites

- Docker installed on your system
- Docker Compose installed on your system

## Quick Start

1. **Configure environment variables** (optional)
   
   Edit the `.env` file to customize MySQL credentials:
   ```bash
   MYSQL_ROOT_PASSWORD=rootpassword
   MYSQL_DATABASE=classicmodels
   MYSQL_USER=dbuser
   MYSQL_PASSWORD=dbpassword
   MYSQL_PORT=3306
   ```

2. **Start the MySQL container**
   ```bash
   docker-compose up -d
   ```

3. **Wait for the database to initialize**
   
   The first startup will take a moment as it creates the database and loads the sample data. You can check the logs:
   ```bash
   docker-compose logs -f mysql
   ```

4. **Connect to the database**

   Using MySQL client:
   ```bash
   mysql -h 127.0.0.1 -P 3306 -u dbuser -p
   # Enter password: dbpassword
   ```

   Or using docker exec:
   ```bash
   docker exec -it mysql-classicmodels mysql -u dbuser -p classicmodels
   ```

## Configuration

All configuration is done through environment variables in the `.env` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `MYSQL_ROOT_PASSWORD` | Root user password | `rootpassword` |
| `MYSQL_DATABASE` | Database name to create | `classicmodels` |
| `MYSQL_USER` | Non-root user to create | `dbuser` |
| `MYSQL_PASSWORD` | Password for non-root user | `dbpassword` |
| `MYSQL_PORT` | Port to expose MySQL on host | `3306` |

## Sample Queries

Once connected, try these queries:

```sql
-- Use the database
USE classicmodels;

-- Show all tables
SHOW TABLES;

-- Get all customers
SELECT * FROM customers LIMIT 10;

-- Get orders with customer information
SELECT o.orderNumber, o.orderDate, c.customerName, o.status
FROM orders o
JOIN customers c ON o.customerNumber = c.customerNumber
LIMIT 10;

-- Get product sales summary
SELECT p.productName, SUM(od.quantityOrdered) as totalOrdered
FROM products p
JOIN orderdetails od ON p.productCode = od.productCode
GROUP BY p.productName
ORDER BY totalOrdered DESC
LIMIT 10;
```

## Managing the Container

**Stop the container:**
```bash
docker-compose stop
```

**Start the container:**
```bash
docker-compose start
```

**Remove the container and volumes:**
```bash
docker-compose down -v
```

**View logs:**
```bash
docker-compose logs -f
```

**Check container health:**
```bash
docker-compose ps
```

## Data Persistence

MySQL data is persisted in a Docker volume named `mysql_data`. Even if you stop and remove the container, your data will remain unless you explicitly remove the volume with:
```bash
docker-compose down -v
```

## Connecting from Applications

Use the following connection parameters:

- **Host:** `localhost` or `127.0.0.1`
- **Port:** `3306` (or the value from `.env`)
- **Database:** `classicmodels`
- **Username:** `dbuser` (or the value from `.env`)
- **Password:** `dbpassword` (or the value from `.env`)

### Example Connection Strings

**Python (MySQL Connector):**
```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    port=3306,
    database="classicmodels",
    user="dbuser",
    password="dbpassword"
)
```

**Node.js (mysql2):**
```javascript
const mysql = require('mysql2');

const connection = mysql.createConnection({
  host: 'localhost',
  port: 3306,
  database: 'classicmodels',
  user: 'dbuser',
  password: 'dbpassword'
});
```

**Java (JDBC):**
```java
String url = "jdbc:mysql://localhost:3306/classicmodels";
String user = "dbuser";
String password = "dbpassword";
Connection conn = DriverManager.getConnection(url, user, password);
```

## Troubleshooting

**Port already in use:**
If port 3306 is already in use, change the `MYSQL_PORT` in `.env` file to another port (e.g., `3307`).

**Connection refused:**
Make sure the container is running and healthy:
```bash
docker-compose ps
```

**Reset database:**
To reset the database to its initial state:
```bash
docker-compose down -v
docker-compose up -d
```

## File Structure

```
.
├── docker-compose.yml          # Docker Compose configuration
├── .env                        # Environment variables
├── init/
│   └── 01-schema-and-data.sql # Database initialization script
└── README.md                   # This file
```

## Notes

- The sample data includes a subset of the full classicmodels database for demonstration purposes
- SQL scripts in the `init/` directory are executed in alphabetical order on first startup
- The database is initialized only on the first run when the data volume is empty
- To add more initialization scripts, place them in the `init/` directory with a `.sql` extension

## References

- [MySQL Docker Official Image](https://hub.docker.com/_/mysql)
- [MySQL Tutorial Sample Database](https://www.mysqltutorial.org/getting-started-with-mysql/mysql-sample-database/)
