# Product & Category Management – Spring MVC + JSP

A web app to manage product categories and products (add, find, list, update, delete), built as a 2022 machine test.

## Tech stack

Java · Spring MVC 5.3 · JSP · Hibernate 5.6 (JPA) · MySQL · Lombok · Maven (WAR)

## Features

- Category master: add, find, list, update and delete categories
- Product master: add, find and list products
- JSP views for each screen

## Run locally

1. Install Java, Maven, MySQL and a servlet container such as Apache Tomcat 9.
2. In `machintest/source/META-INF/persistence.xml`, replace `YOUR_DB_PASSWORD` with your local MySQL password. Don't commit your real password.
3. Build the WAR:
   ```bash
   cd machintest
   mvn clean package
   ```
4. Deploy the WAR from `target/` to Tomcat and open the app in your browser.

## Project structure

```
machintest/
├── src/main/java/com/test/machintest/   # controller, services, repository, entities
├── src/main/webapp/WEB-INF/             # JSP views and Spring config
└── source/META-INF/persistence.xml      # JPA / database settings
```
