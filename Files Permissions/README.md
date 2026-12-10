
# Linux File Permissions and Ownership

## Objective
Learn to manage file permissions and ownership in Linux.

## 1. Create a File
```bash
touch file1.txt
```

## 2. Check Permissions
```bash
ls -l file1.txt
```

## 3. Change Permissions
```bash
chmod 640 file1.txt
```

## 4. Verify Permissions
```bash
ls -l file1.txt
```

## 5. Change File Owner
```bash
sudo chown student file1.txt
```

## 6. Change Group Ownership
```bash
sudo chown :linuxadmins file1.txt
```

## 7. Verify Ownership
```bash
ls -l file1.txt
```

## Commands Used
- chmod
- chown
- ls -l
- touch

## Default Permissions
- Common file permissions: 644
- Common directory permissions: 755
- Actual defaults depend on umask.

## Environment
RHEL / CentOS Linux

## Practical Status
Completed
