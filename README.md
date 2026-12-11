# Pahana Billing System

A web application for running a shop's billing: manage customers and items, create itemised bills and export them as PDF receipts. Built with Jakarta EE (Servlets and JSP) and MySQL, using a layered architecture with JUnit 5 tests.

<!-- Add a screenshot here, e.g.
![Billing screen](docs/billing.png) -->

## Features

- **Login:** a session-based login, with a servlet filter that protects every page.
- **Customers:** add, edit, delete and view customer accounts.
- **Items:** add, edit, delete and view items, with search by name.
- **Billing:** build a bill from several items and quantities. Line totals and the bill total are calculated automatically.
- **PDF receipts:** export any bill as a PDF, generated with OpenPDF.
- **Bill history:** view past bills and their line items.
- **Help page:** usage guidance for staff.

## Architecture

The code is organised by feature, and each feature has the same layers:

```
servlet  →  service  →  DAO  →  MySQL
(HTTP)      (rules)     (SQL)
```

```
src/main/java/com/pahana/pahanabilling/
  auth/      Login, logout and the auth filter
  customer/  Entity, DAO, service, servlet
  item/      Entity, DAO, service, servlet
  billing/   Bill and BillItem entities, DAOs, billing service, servlet
  util/      Database connection, PDF export
src/main/webapp/   JSP views (dashboard, customers, items, bill, receipt, history)
src/test/java/     JUnit 5 tests
```

- **DAO pattern:** all SQL lives in DAO classes, so servlets and services never touch the database directly.
- **Prepared statements** are used for every query that takes user input.

## Tech stack

Java 21 · Jakarta Servlet 6.1 · JSP and JSTL · MySQL (Connector/J) · OpenPDF · Gson · JUnit 5 · Maven

## Running it locally

You need JDK 21, MySQL and a Jakarta EE servlet container such as **Apache Tomcat 11**.

**1. Database.** Create a database called `pahana_billing` with these tables:

| Table | Columns the app uses |
| --- | --- |
| `customers` | `customer_id`, `account_number`, `name`, `address`, `phone`, `units_consumed` |
| `items` | `item_id`, `name`, `price` |
| `bills` | `bill_id`, `customer_id`, `total_amount`, `date_time` |
| `bill_items` | `bill_id`, `item_id`, `quantity`, `unit_price`, `subtotal` |

Set your MySQL username and password in `src/main/java/com/pahana/pahanabilling/util/DBConnection.java`.

**2. Build**

```bash
./mvnw clean package          # Windows: mvnw.cmd clean package
```

**3. Deploy.** Copy `target/PahanaBilling-1.0-SNAPSHOT.war` into Tomcat's `webapps/` folder, start Tomcat, and open http://localhost:8080/PahanaBilling-1.0-SNAPSHOT/. The login details are set in `LoginServlet.java`.

## Tests

```bash
./mvnw test
```

The tests cover bill calculations, the customer and item DAOs, and PDF export.

## Author

**Upeja Perera**, full stack developer, Colombo, Sri Lanka
[GitHub](https://github.com/Upeja) · [LinkedIn](https://www.linkedin.com/in/upeja-perera-7528a7260/)
