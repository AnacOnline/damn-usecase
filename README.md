# damn-usecase

### Stop memorizing. Start understanding.

A collection of practical programming use cases, patterns, examples, techniques, and exercises.

**Learn by doing. Understand by experimenting.**

---

## 📖 About

**damn-usecase** is an open learning repository designed to explore programming concepts through practical examples rather than just theory.

The goal is simple:

* **Understand** how a concept works.
* **Discover** why it exists.
* **Learn** when to use it.
* **Explore** real-world applications.
* **Practice** through exercises and examples.

> Instead of memorizing syntax, focus on understanding the logic behind it.

---

## 🌐 Website

Explore the learning platform directly online:

**👉 [https://anaconline.github.io/damn-usecase/](https://anaconline.github.io/damn-usecase/)**

---

## 📚 Topics

### 1. Regular Expressions

Learn how to recognize, validate, extract, and manipulate text using regular expressions.

**Topics include:**

* Regex fundamentals
* Character classes, quantifiers, and anchors
* Groups, capturing, and backreferences
* Lookaheads and lookbehinds
* Email, IPv4 address, and URL validation
* HTML escaping with `htmlspecialchars()`
* Text extraction and pattern matching

### 2. Programming

Explore programming concepts and understand how they work in practice.

**Topics include:**

* C and C++ fundamentals
* Variables, data types, pointers, and memory management
* Functions
* Data structures (Stack, Queue, etc.)
* Algorithms, time and space complexity

### 3. Developer Tools

Learn practical tools and techniques used in everyday development.

**Topics include:**

* Git and GitHub
* Linux commands and command-line utilities
* Shell scripting
* Development workflows

### 4. Real-World Use Cases

Discover how programming concepts solve practical problems.

**Examples include:**

* Data and input validation
* HTML output escaping and XSS prevention with `htmlspecialchars()`
* Text processing and pattern matching
* Log analysis and data extraction
* Automation and problem-solving techniques

### 5. Exploits

Understand how common vulnerabilities are exploited in practice, and how to defend against them.

**Topics include:**

* Cross-Site Scripting (XSS): reflected, stored and DOM-based payloads
* Why blocklists built with `str_replace()` fail
* Output escaping with `htmlspecialchars()` and defense in depth
* SQL injection (SQLi): payloads, similar use cases and prepared statements
* Cross-Site Request Forgery (CSRF): forged actions, CSRF tokens and `SameSite` cookies
* Secure coding habits: context-aware escaping, CSP, cookie flags

### 6. SQL

Learn Structured Query Language step by step, from simple requests to advanced analytical queries.

**Topics include:**

* Beginner: `SELECT`, `WHERE`, `ORDER BY`, `INSERT`, `UPDATE`, `DELETE`
* Intermediate: joins, `GROUP BY`, aggregates, subqueries and `CASE`
* Advanced: CTEs, window functions, set operations, transactions and indexes
* Prepared statements and defense against SQL injection

### 7. Exercises

Practice what you learn through programming challenges across three difficulty levels:

* 🟢 **Beginner**
* 🟡 **Intermediate**
* 🔴 **Advanced**

---

## 📂 Repository Structure

```text
damn-usecase/
├── exercises/
│   └── index.md
├── exploits/
│   ├── csrf.md
│   ├── index.md
│   ├── sqli.md
│   └── xss.md
├── sql/
│   ├── advanced.md
│   ├── beginner.md
│   ├── index.md
│   └── intermediate.md
├── regex/
│   ├── basics.md
│   ├── character-classes.md
│   ├── email-validation.md
│   ├── groups.md
│   ├── htmlspecialchars.md
│   ├── index.md
│   ├── ip-address.md
│   ├── quantifiers.md
│   ├── str-replace.md
│   └── url-validation.md
├── usecases/
│   ├── email-validation.md
│   ├── htmlspecialchars.md
│   ├── index.md
│   ├── ip-address.md
│   └── url-validation.md
├── .gitignore
├── Gemfile
├── Gemfile.lock
├── _config.yml
├── index.md
└── README.md
```

---

## 🗂️ Project Organization

| File / Directory | Description |
| --- | --- |
| `index.md` | Website homepage |
| `README.md` | Repository documentation |
| `_config.yml` | Jekyll configuration |
| `Gemfile` | Ruby dependencies |
| `regex/` | Regular expression lessons |
| `usecases/` | Practical programming examples |
| `exploits/` | Security exploits and their defenses (XSS, SQL injection, CSRF) |
| `sql/` | SQL lessons: Beginner, Intermediate and Advanced |
| `exercises/` | Programming challenges |

---

## 🎯 Learning Approach

Each topic follows a practical learning structure. The objective is not simply to provide solutions, but to explain the reasoning behind them.

| Section | Purpose |
| --- | --- |
| **Concept** | Understand the fundamentals |
| **Objective** | Know what you are trying to achieve |
| **Pattern / Code** | Explore the implementation |
| **Examples** | See valid and invalid cases |
| **Explanation** | Understand how it works |
| **Use Cases** | Discover practical applications |
| **Exercises** | Practice independently |

---

## 🛣️ Learning Roadmap

| Level | Focus | Goal |
| --- | --- | --- |
| **01 – Beginner** | Fundamentals and syntax | Build a solid foundation |
| **02 – Intermediate** | Groups, quantifiers, structures | Understand core patterns |
| **03 – Advanced** | Complex techniques and algorithms | Solve challenging problems |
| **04 – Practical** | Validation, extraction, parsing | Apply knowledge to real-world tasks |

---

## 💻 Technologies

Depending on the topic, examples and exercises may use:

* **Languages:** C / C++, Python, JavaScript, PHP, SQL, Bash
* **Tools & Standards:** Regular Expressions, Git & GitHub, Linux, Jekyll

---

## ⚙️ Run Locally

The website is built using **Jekyll** and the **Just the Docs** theme.

### Prerequisites

* Ruby
* RubyGems
* Bundler

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/AnacOnline/damn-usecase.git

```


2. **Enter the project directory:**
```bash
cd damn-usecase

```


3. **Install dependencies:**
```bash
bundle install

```


4. **Start the local development server:**
```bash
bundle exec jekyll serve

```


5. **Open your browser and visit:**
```text
http://localhost:4000/damn-usecase/

```



---

## 🤝 Contributing

Contributions, suggestions, corrections, and new examples are always welcome!

### How to Contribute

1. **Fork** the repository.
2. **Create** a new branch (`git checkout -b feature/your-usecase`).
3. **Add** your example, exercise, or improvement.
4. **Commit** your changes (`git commit -m "Add new use case"`).
5. **Submit** a Pull Request.
6. ⭐ **Star the repository** if you find it useful!

### Guidelines

When contributing, please ensure your examples are:

* Simple and understandable
* Practical and relevant
* Properly explained and consistent with the project's learning structure

---

## 💡 Philosophy

> Programming is not about memorizing everything. It is about understanding concepts, recognizing problems, and knowing which tools to use.
> **Don't just learn how something works. Learn when, why, and where to use it.**

---

## 👨‍💻 Author

Created and maintained by [@AnacOnline](https://github.com/AnacOnline).