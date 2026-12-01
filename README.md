# AntHide

AntHide is a Java Swing desktop application for storing and managing passwords and account credentials in a local MySQL database.

## Features

- Create and log in to user accounts
- Store credentials for Facebook, Instagram, email, Twitter, and two custom links
- Edit or delete saved credentials
- Copy decrypted credentials to the clipboard
- Encrypt stored values with AES
- Simple graphical interface built with Java Swing

## Screenshots

![Login](https://github.com/thewhiteant/AntHide/assets/27861778/7a54de56-0cc5-4ee1-9481-eb1b3c3cc393)
![Signup](https://github.com/thewhiteant/AntHide/assets/27861778/7bf51969-954c-4465-94dd-ae4a6862139c)
![Main window](https://github.com/thewhiteant/AntHide/assets/27861778/5bd62326-ebad-4cac-b645-b0134be3b020)
![Credential management](https://github.com/thewhiteant/AntHide/assets/27861778/15acaa6c-794b-45ae-aa23-8462c0d0cf8f)
![Editor](https://github.com/thewhiteant/AntHide/assets/27861778/23b439db-dd15-4059-928e-3cb356300134)

## Technologies

- Java 17
- Java Swing
- MySQL
- JDBC
- MySQL Connector/J 5.1.42

## Requirements

- JDK 17 or later
- A local MySQL server
- MySQL Connector/J (included in `External_JAR/`)
- An IDE that supports IntelliJ IDEA projects, such as IntelliJ IDEA

## Database Setup

Start MySQL and create a database named `anthide`:

```sql
CREATE DATABASE anthide;
USE anthide;
```

Create the `logins` table used by the application:

```sql
CREATE TABLE logins (
    id INT NOT NULL AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    fb TEXT,
    ins TEXT,
    mail TEXT,
    twt TEXT,
    lnk1 TEXT,
    lnk2 TEXT,
    PRIMARY KEY (id),
    UNIQUE (username)
);
```

The application expects MySQL to be available at:

```text
jdbc:mysql://localhost/anthide
```

It currently uses the `root` account with an empty password. Update the connection strings in `src/Design_Login.java`, `src/Design_signup.java`, `src/Design_Main.java`, and `src/Editor_Window.java` if your local MySQL credentials differ.

## Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/thewhiteant/AntHide.git
   cd AntHide
   ```

2. Open `SwingLearnProject.iml` or the project directory in IntelliJ IDEA.
3. Confirm that JDK 17 is configured and `External_JAR/mysql-connector-java-5.1.42-bin.jar` is on the module classpath.
4. Create the MySQL database and table described above.
5. Run `src/Main.java`.

The application uses relative paths for images under `sources/`, so run it from the repository's root directory.

## Project Structure

```text
AntHide/
├── src/
│   ├── Main.java             # Application entry point
│   ├── Design_Login.java     # Login interface
│   ├── Design_signup.java    # Registration interface
│   ├── Design_Main.java      # Credential dashboard
│   ├── Editor_Window.java    # Edit/delete credential interface
│   └── Functionalities.java  # Encryption and utility functions
├── sources/                  # Interface images and icons
├── External_JAR/             # MySQL JDBC driver
└── SwingLearnProject.iml     # IntelliJ IDEA module configuration
```

## Security Notice

This project is a learning/OOP project and is not intended for production password storage.

The current implementation has security limitations, including a hard-coded encryption key, local plaintext database configuration, and SQL statements that are vulnerable to injection. For real use, replace it with parameterized JDBC queries, environment-based secrets, modern password hashing and credential encryption, and secure database access controls.

## License

No license is currently specified for this project.
