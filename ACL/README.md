# Linux ACL (Access Control Lists)

## Objective
To learn how to provide advanced permissions, give permissions to a specific user or a group , apply ACL recursively, remove ACL entries

## 1. Create a file
```bash
touch aclfile.txt
```

## 2. Check Default Permissions
```bash
ls -l aclfile.txt
```

## 3. Set ACL for a user
```bash
setfacl -m u:student:rwx aclfile.txt
```

## 4. Set ACL for a group
```bash
setfacl -m g:linuxadmin:r aclfile.txt
```

## 5. View ACL 
```bash
getfacl aclfile.txt
```

## 6. Remove ACL for user
```bash
setfacl -x u:student aclfile.txt
```

## 7. Remove ACL for group 
```bash
setfacl -x g:linuxadmin aclfile.txt
```

## 8. Remove all ACL entries
```bash
setfacl -b aclfile.txt
```

## 9. Apply ACL recursively
```bash
setfacl -Rm u:student:rwx aclfile.txt
```

## Commands Used
- setfacl
- getfacl

## Environment
RHEL / CentOS Linux

## Practical Status
Completed
