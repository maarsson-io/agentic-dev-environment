# Install MySQL

Install MySQL Server from the official Ubuntu repositories:

```bash
sudo apt install -y mysql-server
```

The installed MySQL version depends on the Ubuntu release:

| Ubuntu version | MySQL version |
|---|---|
| 24.04 LTS | 8.0 |
| 26.04 LTS | 8.4 |

Enable and start the service:

```bash
sudo systemctl enable --now mysql
```

Verify the installation:

```bash
mysql --version
sudo systemctl is-active mysql
```

Expected service status: `active`.

## Verify Local Access

Connect using Ubuntu's default administrative authentication:

```bash
sudo mysql
```

Inside the MySQL shell:

```sql
SELECT VERSION();
EXIT;
```

## Verify Network Binding

Check which network interfaces MySQL listens on:

```bash
sudo ss -lntp | grep -E ':(3306|33060)\b'
```

MySQL should listen only on loopback interfaces (`127.0.0.1` or `::1`) unless access through another interface is explicitly required and secured.

> [!IMPORTANT]
> Do not expose MySQL to external networks. Development databases should remain accessible only inside the VM unless access is explicitly required and secured.

## Create Per-Project Database and User

Each project should have its own MySQL database and user, with permissions restricted to that database. Perform this step whenever a new project is added to the development environment. It is not required during the initial VM setup.

Open the MySQL shell:

```bash
sudo mysql
```

Create a database and a dedicated user (replace `project_name` and the password with project-specific values):

```sql
CREATE DATABASE project_name
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER 'project_name'@'localhost'
  IDENTIFIED BY 'UNIQUE_STRONG_PASSWORD';

GRANT ALL PRIVILEGES ON project_name.*
  TO 'project_name'@'localhost';
```

Verify the permissions:

```sql
SHOW GRANTS FOR 'project_name'@'localhost';
```

Exit MySQL:

```sql
EXIT;
```

Configure the project's `.env` file:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=project_name
DB_USERNAME=project_name
DB_PASSWORD=UNIQUE_STRONG_PASSWORD
```

> [!NOTE]
> These permissions allow Laravel migrations and normal application database operations, but do not grant access to other project databases. Use unique credentials for each project.

> Database-level permissions are a useful restriction, but they do not isolate projects from an agent that can access other projects' files or execute privileged system commands.

## Optional: Create a Global Development User

Optionally create a MySQL user for database administration through SSH-tunneled connections from the macOS host, without using the `root` account.

Open the MySQL shell:

```bash
sudo mysql
```

Create the user with a strong, unique password:

```sql
CREATE USER 'dev'@'localhost' IDENTIFIED BY 'YOUR_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON *.* TO 'dev'@'localhost';
```

Exit the MySQL shell:

```sql
EXIT;
```

Verify password-based authentication:

```bash
mysql -u dev -p -h 127.0.0.1
```

> [!CAUTION]
> Creating a global `dev` user is an **optional convenience**, primarily intended for database administration from host applications such as Sequel Ace or TablePro over SSH.
>
> This user has broad privileges across all databases. If its credentials are compromised or exposed to an AI agent, every development database may be affected.
>
> **For application connections, use a separate MySQL user for each project**, granting privileges only on that project's database. Do not use the global `dev` credentials in project `.env` files.
>
> Project-specific database permissions reduce accidental cross-project access but do not provide complete isolation, particularly when the agent can execute commands with elevated privileges.


---

<table>
  <tr>
    <td align="left"><a href="install_nodejs.md">&larr; Install Node.js (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_postgresql.md">Install PostgreSQL (Optional) &rarr;</a></td>
  </tr>
</table>
