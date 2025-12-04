# Student Management System (Java Swing + MySQL)

Features:
- Student model with roll number, name, grade, email, phone.
- DAO (StudentDAO) using JDBC for MySQL.
- Swing-based GUI to Add / Update / Delete / Search / List students.
- Maven build that creates a fat-jar for easy running.
- `config.properties` used for DB connection; `schema.sql` to create DB + sample data.

## Setup
1. Edit `src/main/resources/config.properties` with your MySQL credentials.
2. Execute `src/main/resources/schema.sql` in your MySQL client to create database and sample records.
3. Build the project:
   ```
   mvn clean package
   ```
   This will create `target/StudentManagementSystem-1.0-SNAPSHOT-jar-with-dependencies.jar`.

4. Run:
   ```
   java -jar target/StudentManagementSystem-1.0-SNAPSHOT-jar-with-dependencies.jar
   ```

## Notes
- Required fields: Roll Number, Name, Grade.
- Validation ensures roll > 0 and required fields are present.
- For security, avoid committing real DB credentials to git. Use environment variables or CI secrets in production.

Good luck with your internship submission — edit README if you want a short feature summary for reviewers.
