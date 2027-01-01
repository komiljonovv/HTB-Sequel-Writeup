# Hack The Box — Sequel

![platform](https://img.shields.io/badge/platform-HackTheBox-9FEF00)
![OS](https://img.shields.io/badge/OS-Linux-1793D1)
![difficulty](https://img.shields.io/badge/difficulty-Very%20Easy-2ECC71)

> **Target:** 10.129.95.232 &nbsp; **OS:** Linux &nbsp; **Difficulty:** Very Easy &nbsp; **Attack path:** exposed MariaDB → `root` login with no password → read flag from application table

## Summary

Sequel exposes a single service: a **MariaDB** database server on port 3306. The `root` account is reachable from the network and has **no password**, so any client can connect directly. Enumerating the databases reveals a custom `htb` database whose `config` table stores application settings — including a row named `flag` that holds the flag value.

## 1. Reconnaissance

### Nmap

![nmap](images/t1_nmap.png)

| Port | Service | Version |
|------|---------|---------|
| 3306/tcp | MySQL | MariaDB 10.3.27 (`5.5.5-10.3.27-MariaDB-0+deb10u1`) |

A full port scan shows only 3306 open. The `mysql-info` script confirms the backend is MariaDB 10.3.27 and that it uses `mysql_native_password` auth — inviting a direct client connection.

## 2. Database access — root, no password

Connecting with the MySQL/MariaDB client as `root` with no password succeeds immediately:

![mysql](images/t2_mysql.png)

```sql
mysql -h 10.129.95.232 -u root
...
MariaDB [(none)]> show databases;
```

Four databases are present; three (`information_schema`, `mysql`, `performance_schema`) are standard, so the interesting one is **`htb`**. Inside it are two tables, `config` and `users`. Dumping `config` reveals the flag:

```sql
MariaDB [htb]> use htb;
MariaDB [htb]> select * from config;
...
|  5 | flag | 7b4bec00d1a39e3dd4e021ec3d915da8 |
```

## Flag

| Flag | Value |
|------|-------|
| flag | `7b4bec00d1a39e3dd4e021ec3d915da8` |

## Task answers

| # | Question | Answer |
|---|----------|--------|
| 1 | During our scan, which port do we find serving MySQL? | 3306 |
| 2 | What community-developed MySQL version is the target running? | MariaDB |
| 3 | Which switch specifies a login username in the MySQL client? | `-u` |
| 4 | Which username logs into this MariaDB instance without a password? | root |
| 5 | Which symbol selects everything inside a table in a query? | `*` |
| 6 | Which symbol ends each SQL query? | `;` |
| 7 | Name of the fourth database, unique to this host? | htb |
| 8 | Command in MySQL to select a database to interact with? | use |
| 9 | Command in MySQL to show the columns of a given table? | describe |
| 10 | Which table has an entry containing a value called `flag`? | config |

## Remediation

- **Set a strong password for `root`** and every database account; never leave an account passwordless.
- **Bind MariaDB to localhost** (`bind-address = 127.0.0.1`) or restrict 3306 with a firewall so it isn't reachable from the network.
- **Apply least privilege** — applications should use a dedicated limited account, not `root`.
- **Don't store secrets in plaintext** inside application tables.

---

*For authorized Hack The Box lab use / educational purposes only.*
