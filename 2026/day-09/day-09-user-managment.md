# 🚀 Day 9 – Linux User, Group & Permission Management | 90 Days of DevOps

Today, I learned how to manage **Linux users, groups, shared directories, and file permissions**. These are important concepts for managing access and maintaining security in a Linux environment.

## 1. Creating a New User

In Linux, we use the `useradd` command to create a new user.

Before using this command, we need to understand the following:

- `sudo`: Provides administrative privileges.
- `-m`: Creates a home directory for the new user.
- `-s`: Specifies the login shell for the user.

**Command:**

```bash
sudo useradd -m -s /bin/bash username
```

To find the location of Bash, use:

```bash
which bash
```

## 2. Setting a Password for the User

After creating a user, we need to assign a password using the `passwd` command.

**Command:**

```bash
sudo passwd username
```

- Enter the new password.
- Re-enter the password for confirmation.
- The password will not be visible while typing. This is a normal Linux security feature.
- Linux stores the password as a hash, not as plain text.

**Verification:**

```bash
cat /etc/passwd
ls /home/
```

![Set Password](./images/password.png)

## 3. Creating a Group

Groups help us manage permissions for multiple users efficiently.

To create a new group, use the `groupadd` command.

**Command:**

```bash
sudo groupadd group_name
```

**Verification:**

```bash
cat /etc/group
```

This command displays the groups available in the Linux system.

## 4. Assigning Users to Groups

We can add an existing user to a group using the `usermod` command.

**Command:**

```bash
sudo usermod -aG group_name username
```

**Understanding the options:**

- `-a`: Appends the user to an additional group.
- `-G`: Specifies the supplementary group.

**Verification:**

```bash
groups username
```

Or:

```bash
id username
```

## 5. Creating a Shared Directory

Now, let's create a directory where members of a particular group can share files.

We will create a directory inside the `/opt` folder.

**Command:**

```bash
sudo mkdir -p /opt/dev-project
```

**Verification:**

```bash
ls -ld /opt/dev-project
```

## 6. Changing the Group Owner

To allow a specific group to manage the shared directory, we need to change its group ownership.

We use the `chgrp` command for this purpose.

**Command:**

```bash
sudo chgrp group_name /opt/dev-project
```

**Verification:**

```bash
ls -ld /opt/dev-project
```

## 7. Changing Directory Permissions

Linux provides the `chmod` command to manage file and directory permissions.

**Command:**

```bash
sudo chmod 775 /opt/dev-project
```

**Understanding Permission 775:**

| Number | Permission | Meaning |
|---|---|---|
| 7 | rwx | Read, Write, Execute |
| 7 | rwx | Read, Write, Execute |
| 5 | r-x | Read and Execute |

This means:

- **Owner:** Full permissions.
- **Group:** Full permissions.
- **Others:** Read and execute permissions.

**Verification:**

```bash
ls -ld /opt/dev-project
```

Expected permission output:

```text
drwxrwxr-x
```

## 8. Practical Task – User & Group Management

Finally, I completed a practical task to understand how Linux user and group management works.

### Tasks Completed:

- Created a new Linux user.
- Set a password for the user.
- Created a new group.
- Added users to the group.
- Created a shared directory.
- Changed the group ownership.
- Configured directory permissions to `775`.
- Verified user access and directory permissions.

![Day 9 Practical Task](./images/day_9_task.png)

---

## 📚 Key Learnings

Today, I learned:

1. How to create and manage Linux users.
2. How to set and manage user passwords.
3. How to create Linux groups.
4. How to assign users to groups.
5. How to manage directory ownership.
6. How to configure Linux file and directory permissions.
7. How to create shared directories for team collaboration.

**Learning continues! 🚀**

#90DaysOfDevOps #DevOps #Linux #LinuxAdministration #LearningDevOps