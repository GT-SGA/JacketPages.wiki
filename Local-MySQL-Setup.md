### For Windows:
1. [Download](https://dev.mysql.com/downloads/file/?id=476476)
    * Make sure MySQL shell is being installed too
2. [This is the dump of the jacketpages_dev database](https://drive.google.com/open?id=1KzrzMcBfFQ9dXdudaBUc6rV2vuFdp5N8))
3. Open MySQL shell and in SQL mode:
```
create database jpdev; 
use jpdev; 
source path-to-wherever-you-downloaded-that-sql-dump; 
Connect;
```
4. Try adding a new connection in the MySQL workbench (also installed by the installer). All the defaults should work fine.
5. Test the project using `npm start`

### For MacOS:
1. To install MySQL:
```
Brew install MySQL
Brew services start MySQL
mysql -u root
```
2. Follow the rest of the instructions given for Windows setup.

### Troubleshooting
NOTE: Unless another user was created in setup process, username will always be root
* When starting MySQL in JS mode, if a 'cannot connect to server' error happens
    1. In MySQL shell, `\connect username@localhost`
* On source command for MySQL shell, use ./
* If you get an error saying `Authentication plugin 'caching_sha2_password' cannot be loaded`: 
    1. In MySQL Workbench `ALTER USER 'username'@'localhost' IDENTIFIED WITH mysql_native_password;`
    2. If that doesnt work `ALTER USER 'username' IDENTIFIED WITH mysql_native_password`
    3. Then you should be able to connect with node.js using the root credentials you created during setup
* If `npm start` fails because of `Client does not support authentication protocol requested by server; consider upgrading MySQL client`:
    1. In MySQL Workbench: ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
    2. Try statements above