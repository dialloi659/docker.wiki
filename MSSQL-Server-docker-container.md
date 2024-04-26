### How to Set Up a SQL Server Container in a Few Simple Steps

Here's how to do it:

#### Step 1: Pull the SQL Server Docker Image
First things first, pull the latest SQL Server image from Microsoft:

```bash
docker pull mcr.microsoft.com/mssql/server:2022-latest
```

This fetches the SQL Server 2022 image to your local Docker playground.

#### Step 2: Create the SQL Server Container
Now, let's spin up the SQL Server container with some essential settings:

```bash
docker run -e "ACCEPT_EULA=y" -e "MSSQL_SA_PASSWORD=sa" -p 1433:1433 -d --name dev-sqlserver mcr.microsoft.com/mssql/server:2022-latest
```

- `-e "ACCEPT_EULA=y"`: Agrees to SQL Server's license terms.
- -e "MSSQL_SA_PASSWORD=StrongPwd123!": Sets the SA (admin) password. This password must meet SQL Server password requirements, such as containing upper and lowercase letters, digits, and special characters.
- `-p 1433:1433`: Maps port 1433 from your machine to the container for SQL Server access.
- `-d`: Runs the container in the background.
- `--name dev-sqlserver`: Gives the container a name for easy reference.

And voilà! Your SQL Server container named "dev-sqlserver" is up and running.

#### Step 3: Adding a New User
Now, suppose you want to add a new user. Here's how:

1. Connect to SQL Server using your preferred tool (like SQL Server Management Studio).
2. Use these details:
   - **Server**: localhost (or your Docker host's IP)
   - **Authentication**: SQL Server Authentication
   - **Username**: sa
   - **Password**: (the one you set earlier)

3. Run this SQL query to create a new user:

   ```sql
   CREATE LOGIN [NewUser] WITH PASSWORD = 'YourStrongPassword';
   CREATE USER [NewUser] FOR LOGIN [NewUser];
   ```

   Replace `[NewUser]` with your desired username and `'YourStrongPassword'` with a secure password.

4. Grant the user permissions using `GRANT` statements as needed.

That's it! You're all set with your SQL Server container, ready to rock your data world :).

#GLGV #GeekLifeGoodVibes