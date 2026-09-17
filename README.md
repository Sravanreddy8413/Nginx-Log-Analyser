https://roadmap.sh/projects/nginx-log-analyser

# 🔎 Nginx Log Analyser

A beginner-friendly **Linux Bash/Shell Scripting project** that analyzes Nginx access logs from the command line.

The project demonstrates how common Linux commands such as `awk`, `sort`, `uniq`, `grep`, `sed`, and `head` can be combined to extract useful information from web server logs.

---

## 📌 Project Overview

Nginx access logs contain valuable information about incoming HTTP requests.

By analyzing these logs, DevOps engineers can identify:

* Which IP addresses generate the most requests
* Which URLs are requested most frequently
* Which HTTP status codes occur most often
* Which user agents access the application

This project creates a simple command-line tool to automate these tasks.

---

# 🎯 Project Goal

Create a shell script that reads an Nginx access log file and displays:

1. Top 5 IP addresses with the most requests
2. Top 5 most requested paths
3. Top 5 HTTP response status codes
4. Top 5 user agents

---

# 🚀 Features

* ✅ Command-line log analysis
* ✅ Top 5 IP addresses
* ✅ Top 5 requested paths
* ✅ Top 5 HTTP status codes
* ✅ Top 5 user agents
* ✅ Uses standard Linux commands
* ✅ No external programming language required
* ✅ Simple and portable Bash script
* ✅ Easy to extend for production monitoring

---

# 🏗️ Project Structure

```text
nginx-log-analyser/
│
├── nginx-log-analyser.sh
├── nginx-access.log
└── README.md
```

---

# 🛠️ Technologies Used

| Technology / Command | Purpose                |
| -------------------- | ---------------------- |
| Linux                | Operating system       |
| Bash                 | Shell scripting        |
| Nginx                | Web server             |
| `awk`                | Extract log fields     |
| `sort`               | Sort results           |
| `uniq`               | Count duplicate values |
| `head`               | Display top results    |
| `grep`               | Search/filter logs     |
| `sed`                | Text processing        |

---

# 📋 Requirements

You need:

* Linux
* Bash
* Nginx log file
* Standard Linux utilities

Check Bash:

```bash
bash --version
```

Check `awk`:

```bash
awk --version
```

Check `sort`:

```bash
sort --version
```

---

# 📥 Download Sample Log

The project uses a sample Nginx access log.

Download it with:

```bash
wget https://gist.githubusercontent.com/nilbuild/e66c3b9ea89a1a030d3b739eeeef22d0/raw/77fb3ac837a73c4f0206e78a236d885590b7ae35/nginx-access.log
```

Verify:

```bash
ls -lh ngin
```
