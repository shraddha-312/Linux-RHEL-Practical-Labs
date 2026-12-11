
# Linux Find and Grep Commands

## Objective
To learn how to search for files and directories using the `find` command and search for specific words or patterns inside files using the `grep` command in RHEL/CentOS Linux.

## Environment
- Operating System: Red Hat Enterprise Linux (RHEL) / CentOS
- Platform: VMware Virtual Machine
- Shell: Bash

## 1. FIND Command

The `find` command is used to search for files and directories.

### Commands

```bash
# Find a file by name
find /home -name "file1.txt"

# Find all .txt files
find /home -type f -name "*.txt"

# Find directories only
find /home -type d

# Find files only
find /home -type f

# Find files modified in the last 7 days
find /home -type f -mtime -7

# Find files larger than 10 MB
find /home -type f -size +10M

# Case-insensitive filename search
find /home -iname "FILE1.txt"
```

## 2. GREP Command

The `grep` command is used to search for specific text or patterns inside files.

### Commands

```bash
# Search for a word
grep "hello" file1.txt

# Case-insensitive search
grep -i "hello" file1.txt

# Display line numbers
grep -n "hello" file1.txt

# Recursive search inside directories
grep -r "hello" /home/student

# Display lines that do not match
grep -v "hello" file1.txt

# Count matching lines
grep -c "hello" file1.txt

# Search in multiple text files
grep "hello" *.txt
```

## 3. Combined FIND and GREP Practical

Search for the word `Linux` inside all `.txt` files:

```bash
find /home/student -type f -name "*.txt" -exec grep -n "Linux" {} \;
```

### Explanation
- `find`: Searches for files.
- `-type f`: Selects regular files.
- `-name "*.txt"`: Finds text files.
- `-exec`: Executes another command on matching files.
- `grep -n`: Searches for text and displays line numbers.

## 4. Hands-on Practice

Create sample files:

```bash
mkdir -p ~/findgrep
cd ~/findgrep

echo "Linux is powerful" > file1.txt
echo "I am learning RHEL" >> file1.txt
echo "Linux administration" >> file1.txt
```

Run the following commands:

```bash
find . -type f -name "*.txt"
grep -n "Linux" file1.txt
grep -i "rhel" file1.txt
```

## 6. Screenshots
<img width="1052" height="350" alt="Screenshot 2026-12-11 224910" src="https://github.com/user-attachments/assets/6b3dc09e-c122-4cd0-ad1b-aab07cb17185" />
<img width="737" height="376" alt="Screenshot 2026-12-11 225040" src="https://github.com/user-attachments/assets/329d782b-1251-45ec-af5e-9901a554040b" />
<img width="977" height="777" alt="Screenshot 2026-12-11 225107" src="https://github.com/user-attachments/assets/01446803-81c3-42f8-a0a7-76637e80aa75" />
<img width="817" height="827" alt="Screenshot 2026-12-11 225138" src="https://github.com/user-attachments/assets/bcaef999-91ad-44ba-9aff-dbd7aab646a9" />
<img width="882" height="871" alt="Screenshot 2026-12-11 225153" src="https://github.com/user-attachments/assets/a5a88d04-408f-47d4-aab9-17f7399be3ea" />
<img width="690" height="527" alt="Screenshot 2026-12-11 225212" src="https://github.com/user-attachments/assets/3ced5923-4ebf-4143-8eb8-efbd8effeb8b" />



