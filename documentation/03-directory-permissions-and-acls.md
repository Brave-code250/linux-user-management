# Directory Permissions, SGID and ACLs

## Objective

Create secure shared directories for each department,
prevent unauthorized access and enable file collaboration
between employees in the same department.

## 1. Directory Creation

```bash
sudo mkdir /company
sudo mkdir /company/{it,hr,sales,management}
```

## 2. Directory Ownership

```bash
sudo chown root:IT_Team /company/it
sudo chown root:HR_Team /company/hr
sudo chown root:Sales_Team /company/sales
sudo chown root:Management /company/management
```

## 3. Directory Permissions

```bash
sudo chmod 770 /company/{it,hr,sales,management}
```

Permission 770 allows the owner and department group
to have full access while restricting other users.

## 4. SGID Configuration

```bash
sudo chmod 2770 /company/{it,hr,sales,management}
```

SGID ensures that newly created files and subdirectories
inherit the department's group ownership.

## 5. Umask

The umask command controls default file creation
permissions for a process.

- 0022: Files 644, directories 755
- 0007: Files 660, directories 770

These are standard permissions without default ACLs
or additional special permission bits.

Default ACLs were selected instead of permanently
changing each employee's umask.

## 6. Default ACL Configuration

```bash
sudo setfacl -d -m u::rwx,g::rwx,o::--- /company/it
sudo setfacl -d -m u::rwx,g::rwx,o::--- /company/hr
sudo setfacl -d -m u::rwx,g::rwx,o::--- /company/sales
sudo setfacl -d -m u::rwx,g::rwx,o::--- /company/management
```

Default ACLs allow new files and directories to inherit
appropriate collaboration permissions.

## 7. Verification

```bash
ls -l /company
sudo getfacl /company/{it,hr,sales,management}
```
ls -l /company/
total 0
drwxrws---+ 2 root HR_Team      6 Nov 26 23:18 hr
drwxrws---+ 3 root IT_Team    127 Nov 28 03:15 it
drwxrws---+ 2 root Management   6 Nov 26 23:18 management
drwxrws---+ 2 root Sales_Team   6 Nov 26 23:18 sales


sudo getfacl /company/{it,hr,sales,management}
getfacl: Removing leading '/' from absolute path names
# file: company/it
# owner: root
# group: IT_Team
# flags: -s-
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:other::---

# file: company/hr
# owner: root
# group: HR_Team
# flags: -s-
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:other::---

# file: company/sales
# owner: root
# group: Sales_Team
# flags: -s-
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:other::---

# file: company/management
# owner: root
# group: Management
# flags: -s-
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:other::---


## 8. Security Testing

- Authorized department access
- Unauthorized department access
- SGID group ownership inheritance
- Default ACL inheritance
- Employee file collaboration

## 9. Expected Final Configuration

| Directory | Owner | Group | Mode | Default ACL |
|---|---|---|---|---|
| /company/it | root | IT_Team | 2770 | Enabled |
| /company/hr | root | HR_Team | 2770 | Enabled |
| /company/sales | root | Sales_Team | 2770 | Enabled |
| /company/management | root | Management | 2770 | Enabled |

## Skills Demonstrated

- Linux directory management
- File and directory ownership
- Linux permissions
- Special permissions (SGID)
- Umask configuration
- Access Control Lists
- Department-based access control
- Security testing and troubleshooting

