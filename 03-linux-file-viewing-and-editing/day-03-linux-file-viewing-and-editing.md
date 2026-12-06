# Day 3 – Linux File Viewing and Editing Commands

## 1. Introduction

In Linux, files are used to store information such as employee records, configuration settings, application data, and system logs.

Linux provides different commands to create, view, search, and edit files.

## 2. The touch Command

**Definition:** The `touch` command is used to create an empty file. It can also update the timestamp of an existing file.

**Syntax:**
```bash
touch filename
```

**Example:**
```bash
touch employees.txt
```

**Purpose:** Creates an empty file named `employees.txt`.

## 3. The echo Command

**Definition:** The `echo` command displays text on the terminal or writes text into a file.

**Syntax:**
```bash
echo "text"
```

**Examples:**

Display text:
```bash
echo "Welcome to Linux"
```

Write content into a file:
```bash
echo "101 Rahul IT Pune" > employees.txt
```

Append content:
```bash
echo "102 Amit HR Mumbai" >> employees.txt
```

**Difference between `>` and `>>`:**

- `>` overwrites existing file content.
- `>>` appends new content without removing existing content.

## 4. The cat Command

**Definition:** The `cat` command is used to display the complete content of a file.

**Syntax:**
```bash
cat filename
```

**Example:**
```bash
cat employees.txt
```

Other useful options:

```bash
cat -n employees.txt
cat > newfile.txt
```

- `cat -n` displays content with line numbers.
- `cat > newfile.txt` allows you to enter content into a new file. Press `Ctrl + D` to finish.

## 5. The head Command

**Definition:** The `head` command displays the first 10 lines of a file by default.

**Syntax:**
```bash
head filename
```

**Examples:**

Display the first 10 lines:
```bash
head employees.txt
```

Display the first 3 lines:
```bash
head -n 3 employees.txt
```

**Use:** Useful for checking the beginning of large log files.

## 6. The tail Command

**Definition:** The `tail` command displays the last 10 lines of a file by default.

**Syntax:**
```bash
tail filename
```

**Examples:**

Display the last 10 lines:
```bash
tail employees.txt
```

Display the last 2 lines:
```bash
tail -n 2 employees.txt
```

Monitor a log file continuously:
```bash
tail -f /var/log/messages
```

**Use:** System administrators use `tail -f` to monitor live log updates.

## 7. The more Command

**Definition:** The `more` command displays a file one screen at a time.

**Syntax:**
```bash
more filename
```

**Example:**
```bash
more employees.txt
```

**Useful keys:**
- `Space` – Next page.
- `Enter` – Next line.
- `q` – Quit.

**Use:** Helpful when reading large files.

## 8. The less Command

**Definition:** The `less` command is used to view large files page by page. It allows both forward and backward navigation.

**Syntax:**
```bash
less filename
```

**Example:**
```bash
less employees.txt
```

**Useful keys:**
- `Space` – Move forward one page.
- `b` – Move backward one page.
- `Up Arrow` – Move up.
- `Down Arrow` – Move down.
- `/word` – Search for a word.
- `q` – Quit.

**Difference between more and less:**

- `more` mainly moves forward through a file.
- `less` allows forward and backward navigation.

## 9. The nano Editor

**Definition:** Nano is a simple, beginner-friendly text editor used to create and edit files in Linux.

**Syntax:**
```bash
nano filename
```

**Example:**
```bash
nano employees.txt
```

**Useful shortcuts:**
- `Ctrl + O` – Save file.
- `Enter` – Confirm filename.
- `Ctrl + X` – Exit.
- `Ctrl + W` – Search text.
- `Ctrl + K` – Cut a line.
- `Ctrl + U` – Paste a line.

## 10. The vim Editor

**Definition:** Vim is a powerful text editor used by Linux administrators and developers to create and modify files.

**Syntax:**
```bash
vim filename
```

**Three important modes:**

1. Normal Mode – Used for navigation and commands.
2. Insert Mode – Used to enter or edit text.
3. Command Mode – Used to save, quit, and perform editor commands.

**Useful Vim commands:**

| Command | Purpose |
|---|---|
| `i` | Enter Insert Mode |
| `Esc` | Return to Normal Mode |
| `:w` | Save file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit
