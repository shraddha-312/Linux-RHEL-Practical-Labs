
# Linux User and Group Management

## Objective
To practice user and group administration
in RHEL / CentOS Linux.

## 1. Create a User
```bash
sudo useradd student
sudo passwd student
```

## Create a User with specific user id(UID)
```bash
sudo useradd -u 1010 student
```  

## 2. Verify User
```bash
id student
```

## 3. Create a Group
```bash
sudo groupadd linuxadmins
```

## Create user with specific group id(GID)
```bash
sudo -g 1000 linuxadmins
```

## Change group id
```bash
sudo groupmod -g 1001 linuxadmins
```

## Change group name
```bash
sudo groupmod -n linuxadmins LinuxAdmins
```

## 4. Add User to Group
```bash
sudo gpasswd -a linuxadmins student
```

## Remove user from a group
```bash
sudo gpasswd -d student linuxadmins
```

## 5. Verify Group Membership
```bash
groups student
```

## 6. Delete User
```bash
sudo userdel student
```

## Commands Used
- useradd
- passwd
- id
- groupadd
- usermod
- groups
- userdel

## Environment
- OS: CentOS / RHEL
- Practice: Linux administration lab
