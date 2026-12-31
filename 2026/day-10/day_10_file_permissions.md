# Day 10 – Linux File Management & Permissions | 90 Days of DevOps

## 1. File Creation and Editing

In Linux, we use different commands to create, read, and add content to files.

**Common commands:**

```bash
touch filename.txt       # Create an empty file
cat filename.txt         # Display file content
vim filename.txt         # Open and edit a file
echo "Hello" > file.txt  # Write content (overwrites existing content)
echo "Hello" >> file.txt # Append content to the file
```

![File Creation and Editing](./images/file_and_filesystem.png)

## 2. Reading Files

Linux provides different commands to read and view file contents.

**Common commands:**

```bash
cat filename.txt       # Display the complete file
vim filename.txt       # Open a file in Vim
head filename.txt      # Display the first 10 lines
tail filename.txt      # Display the last 10 lines
```

![Reading Files](./images/file_reading.png)

## 3. Understanding File Permissions

Linux has three basic types of permissions:

- **Read (r):** Allows users to read the file.
- **Write (w):** Allows users to modify the file.
- **Execute (x):** Allows users to execute the file.

Let's understand this using an example:

```bash
-rw-rw-r-- 1 ubuntu ubuntu 44 Dec 31 10:59 file_permission.txt
```

**Understanding the permission structure:**

- `-` : Indicates that this is a regular file.
- `d` : If the first character is `d`, it indicates a directory.
- `rw-` : Owner permissions (Read and Write).
- `rw-` : Group permissions (Read and Write).
- `r--` : Other users' permissions (Read only).

**Permission summary:**

| User Type | Permission | Meaning |
|---|---|---|
| Owner | `rw-` | Read and Write |
| Group | `rw-` | Read and Write |
| Others | `r--` | Read only |

![Linux File Permissions](./images/file_permissions.png)

## 4. Modifying File Permissions

We can modify file permissions using the `chmod` command.

**Example:**

```bash
chmod 755 filename.txt
chmod 644 filename.txt
chmod +x filename.sh
```

- `755` – Owner has full permissions; group and others can read and execute.
- `644` – Owner can read and write; group and others can only read.
- `+x` – Adds execute permission.

![Modifying File Permissions](./images/permissions_to_file.png)

## 5. Testing File Permissions

After modifying permissions, we should test them to understand how different users interact with files.

We can use the following commands:

```bash
ls -l filename.txt       # Check file permissions
whoami                   # Check the current user
cat filename.txt         # Test read permission
echo "Test" >> filename.txt  # Test write permission
```

**What we learned:**

- How to check file permissions.
- How to identify owner, group, and other permissions.
- How to test read and write access.
- How Linux controls access to files.

![Testing File Permissions](./images/permission_testing.png)

---

### Day 10 Summary

Today, I learned about Linux file management, different ways to read and edit files, understanding file permissions, modifying permissions using `chmod`, and testing file access for different users.

**Learning step by step towards becoming a DevOps Engineer!**