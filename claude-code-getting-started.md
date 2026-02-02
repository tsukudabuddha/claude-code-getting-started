# Getting Started with Claude Code: From Beginner to Agent Developer

**A comprehensive guide for complete beginners learning Python, terminal, and AI agent development**

---

## About This Guide

Welcome! This guide is designed to take you from absolute zero programming experience to building sophisticated AI agents with Claude Code. Whether you've never opened a terminal before or written a line of code, this guide will walk you through every step.

### What You'll Learn

By the end of this guide, you will:
- Navigate and use the terminal confidently on your Mac
- Write Python programs from basics to complex applications
- Use Claude Code as an interactive AI tutor and coding partner
- Understand how Large Language Models (LLMs) work
- Build custom AI agents that can automate tasks
- Create sophisticated workflows using the Claude Agent SDK

### How to Use This Guide

This is a **progressive learning path**. Each chapter builds on the previous one, so work through them in order. Don't skip ahead!

- **Read actively**: Don't just read, do the exercises
- **Take your time**: This is an 8-12 week journey with consistent practice
- **Make mistakes**: Errors are learning opportunities
- **Ask Claude**: Use Claude Code itself to help when you're stuck
- **Practice daily**: Even 15-30 minutes daily is better than long irregular sessions

### Timeline

- **Weeks 1-2**: Mac setup and Python basics
- **Weeks 3-4**: Files, git, and Claude Code features
- **Weeks 5-8**: LLMs, MCP servers, and agents
- **Weeks 9-12**: Agent SDK and real projects

Let's begin your journey!

---

## Table of Contents

### Part 1: Foundation
- [Chapter 1: Welcome & Setup](#chapter-1-welcome--setup)
- [Chapter 2: Your First Conversation with Claude Code](#chapter-2-your-first-conversation-with-claude-code)
- [Chapter 3: Python Fundamentals with Claude as Tutor](#chapter-3-python-fundamentals-with-claude-as-tutor)

### Part 2: Intermediate Skills
- [Chapter 4: Working with Files and the Terminal](#chapter-4-working-with-files-and-the-terminal)
- [Chapter 5: Introduction to Claude Code Features](#chapter-5-introduction-to-claude-code-features)

### Part 3: Advanced Concepts
- [Chapter 6: Understanding LLMs and Prompting](#chapter-6-understanding-llms-and-prompting)
- [Chapter 7: Introduction to MCP (Model Context Protocol)](#chapter-7-introduction-to-mcp-model-context-protocol)
- [Chapter 8: Introduction to Agents and Subagents](#chapter-8-introduction-to-agents-and-subagents)
- [Chapter 9: Agent Development Concepts](#chapter-9-agent-development-concepts)

### Part 4: Building Real Agents
- [Chapter 10: Agent SDK Introduction](#chapter-10-agent-sdk-introduction)
- [Chapter 11: Advanced Agent Development](#chapter-11-advanced-agent-development)
- [Chapter 12: Real-World Agent Projects](#chapter-12-real-world-agent-projects)

### Part 5: Mastery & Next Steps
- [Chapter 13: Understanding Claude Code Internals](#chapter-13-understanding-claude-code-internals)
- [Chapter 14: Community and Continued Learning](#chapter-14-community-and-continued-learning)

### Reference
- [Glossary of Terms](#glossary-of-terms)
- [Common Errors Reference](#common-errors-reference)

---

# Part 1: Foundation

> **Goal**: Go from zero to having a working development environment and basic terminal confidence

---

## Chapter 1: Welcome & Setup

### 1.1 What You'll Learn

Welcome to the world of programming and AI! You're about to embark on an exciting journey. By the end of this guide, you'll be able to:

- **Build Python programs** that solve real problems
- **Use Claude Code**, an AI assistant that helps you write better code
- **Create AI agents** that can work autonomously
- **Understand how AI/LLMs work** and use them effectively

This might seem overwhelming now, but remember: every expert was once a beginner. We'll take it one step at a time.

### 1.2 Understanding the Tools

Before we dive in, let's understand what we're going to use:

#### What is a Terminal?

The **terminal** (also called "command line" or "shell") is a text-based way to interact with your computer. Instead of clicking icons and buttons, you type commands. It might seem old-fashioned, but it's incredibly powerful.

Think of it like this: the graphical interface (clicking) is like ordering food by pointing at pictures on a menu. The terminal is like speaking the language fluently and ordering exactly what you want.

#### What is an IDE/Text Editor?

An **IDE** (Integrated Development Environment) or text editor is where you write code. We'll use **VS Code** (Visual Studio Code), which is:
- Free and popular
- Works great with Python
- Has excellent extensions for AI assistance

Think of it as Microsoft Word, but specifically designed for writing code instead of documents.

#### What is Python?

**Python** is a programming language. Just like English or Spanish is a way for humans to communicate, Python is a way to communicate instructions to computers.

Why Python?
- **Beginner-friendly**: Reads almost like English
- **Powerful**: Used by NASA, Google, Netflix, and countless others
- **Versatile**: Web apps, data science, AI, automation, games
- **Great community**: Tons of help and resources available

#### What is Claude Code?

**Claude Code** is an AI-powered command-line tool that:
- Helps you write and understand code
- Acts as an interactive tutor
- Can read, write, and modify files on your computer
- Understands natural language (you talk to it like a person)
- Can build entire projects with you

Think of Claude Code as having an expert programmer sitting next to you, available 24/7, who never gets impatient with questions.

#### What are LLMs?

**LLM** stands for Large Language Model. It's the AI technology behind Claude Code. LLMs:
- Are trained on vast amounts of text from the internet
- Can understand and generate human-like text
- Can reason through problems
- Can write code, explain concepts, and much more

We'll dive deeper into how they work later in the guide.

### 1.3 Mac Setup: Your First Terminal Commands

Let's open the terminal and start learning!

#### Finding and Opening Terminal

1. Press `Cmd + Space` (this opens Spotlight search)
2. Type "terminal"
3. Press `Enter`

You'll see a window with white or black text. Don't be intimidated! It should look something like:

```
MacBook-Pro:~ username$
```

This is called the **prompt**. It's waiting for you to type a command.

#### Understanding the Prompt

Let's break down what you see:

```
MacBook-Pro:~ username$
```

- `MacBook-Pro`: Your computer's name
- `~`: Your current location (more on this soon)
- `username`: Your Mac username
- `$`: Indicates you can type a command

The `~` symbol is shorthand for your "home directory" - think of it as your personal folder on the Mac.

#### Your First Command: `pwd`

Type this and press Enter:

```bash
pwd
```

You'll see something like:

```
/Users/username
```

**What just happened?** `pwd` stands for "Print Working Directory". It tells you where you are in your computer's file system. You're in your home folder!

#### Second Command: `ls`

Now type:

```bash
ls
```

You'll see a list of folders:

```
Applications  Documents  Downloads  Music  Pictures  Desktop
```

**What just happened?** `ls` stands for "list". It shows you all the files and folders in your current location.

#### Third Command: `cd`

Type this:

```bash
cd Desktop
```

Then type `pwd` again. Now you'll see:

```
/Users/username/Desktop
```

**What just happened?** `cd` stands for "Change Directory". You just moved from your home folder to your Desktop folder! Type `ls` and you'll see the files on your desktop.

#### Going Back

To go back to your home folder, type:

```bash
cd ~
```

The `~` symbol always takes you home!

#### Understanding File Paths

A **file path** is like an address for files on your computer. There are two types:

**Absolute paths** start from the root of your computer:
```
/Users/username/Desktop/myfile.txt
```

**Relative paths** start from where you currently are:
```
Desktop/myfile.txt  (if you're in /Users/username)
```

Think of it like giving directions:
- Absolute: "123 Main Street, Springfield, USA" (complete address)
- Relative: "Two blocks north" (depends on where you are)

#### Try This Now

Practice these commands:

1. `pwd` - Where am I?
2. `ls` - What's here?
3. `cd Desktop` - Go to Desktop
4. `pwd` - Confirm I'm on Desktop
5. `ls` - What's on my Desktop?
6. `cd ~` - Go back home
7. `pwd` - Confirm I'm home

Practice until these feel comfortable. They're the foundation of everything else!

### 1.4 Installing Homebrew

**Homebrew** is a "package manager" for Mac. Think of it as an app store for developer tools, but everything is free and installed via the terminal.

Why do we need it? Installing software via Homebrew is much easier than downloading installers, clicking through wizards, and manually setting things up.

#### Installation

Copy and paste this entire command into your terminal and press Enter:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**What's happening?**
- You're downloading a script from Homebrew's website
- Running it to install Homebrew
- It might ask for your Mac password (you won't see characters as you type - this is normal!)

The installation takes a few minutes. You'll see lots of text scrolling by. This is normal!

#### Following Post-Install Instructions

**IMPORTANT**: After installation, Homebrew will show you some commands to run. They'll look like:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Copy and paste these commands exactly as shown**. These commands tell your Mac where to find Homebrew.

#### Verifying Installation

Close your terminal and open a new one (this ensures the changes take effect). Then type:

```bash
brew --version
```

You should see something like:

```
Homebrew 4.2.0
```

Success! You've installed your first developer tool.

#### Common Troubleshooting

**Problem**: "command not found: brew"
**Solution**: Make sure you ran the post-install commands. Close and reopen terminal.

**Problem**: Installation hangs
**Solution**: Make sure you're connected to the internet. Try again in a few minutes.

### 1.5 Installing Python

Macs come with Python pre-installed, but it's usually an older version. Let's install the latest Python 3 using Homebrew.

#### Installation

Type this command:

```bash
brew install python3
```

Homebrew will download and install Python. This takes a few minutes.

#### Understanding `python3` vs `python`

On Mac, typing `python` usually runs Python 2 (old version). We want Python 3, so we use the `python3` command.

#### Verifying Installation

Type:

```bash
python3 --version
```

You should see:

```
Python 3.11.7
```

(The exact version number may differ - that's fine!)

#### Your First Python Command

Try this:

```bash
python3
```

You'll see something like:

```
Python 3.11.7 (main, Dec 4 2024, 12:00:00)
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

The `>>>` is Python's prompt. You're now inside Python! Try typing:

```python
print("Hello, world!")
```

Press Enter. You should see:

```
Hello, world!
```

Congratulations! You just wrote your first Python code!

To exit Python and return to the terminal, type:

```python
exit()
```

Or press `Ctrl + D`.

### 1.6 Installing VS Code

VS Code is where you'll write your Python programs. It's like Microsoft Word, but for code.

#### Installation

1. **Using Homebrew** (easiest):

```bash
brew install --cask visual-studio-code
```

2. **Wait for installation** (takes a few minutes)

3. **Open VS Code**: Press `Cmd + Space`, type "Visual Studio Code", press Enter

#### Opening VS Code from Terminal

Here's a useful trick. In terminal, type:

```bash
code .
```

This opens VS Code in your current directory! The `.` means "here".

(If you get "command not found", open VS Code manually, press `Cmd + Shift + P`, type "shell command", and select "Install 'code' command in PATH")

#### Basic Navigation

When VS Code opens:
- **Left sidebar**: File explorer (shows your files)
- **Main area**: Where you write code
- **Bottom panel**: Terminal (yes, VS Code has a built-in terminal!)

#### Installing the Python Extension

1. Click the Extensions icon in the left sidebar (looks like building blocks)
2. Search for "Python"
3. Click the one by Microsoft (usually first result)
4. Click "Install"

This extension gives you Python superpowers in VS Code: syntax highlighting, code suggestions, and more.

### 1.7 Git Basics

**Git** is version control software. Think of it as "Track Changes" in Microsoft Word, but much more powerful. It lets you:
- Save snapshots of your code over time
- Undo mistakes
- Collaborate with others
- Back up your work to the cloud (via GitHub)

#### Installing Git

Git might already be installed. Check by typing:

```bash
git --version
```

If you see a version number, you're good! If not, install it:

```bash
brew install git
```

#### Basic Git Concepts

Before using git, let's understand three key concepts:

1. **Repository** (or "repo"): A project folder that git is tracking
2. **Commit**: A snapshot of your code at a point in time
3. **Branch**: A parallel version of your code (we'll keep it simple and use just one branch for now)

Think of git like a save system in a video game:
- Repository = your game
- Commit = save point
- You can always load an earlier save if needed

#### Setting Up GitHub

**GitHub** is a website where you can store your git repositories online. You mentioned you just created an account - perfect!

1. Go to [github.com](https://github.com)
2. Sign in with your account
3. We'll come back to this soon

#### Configuring Git

Tell git who you are (use your GitHub email):

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

#### Personal Access Tokens

To push code to GitHub, you need a **Personal Access Token** (like a password, but more secure).

1. Go to GitHub.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a name like "Mac terminal access"
4. Check the `repo` checkbox
5. Click "Generate token"
6. **IMPORTANT**: Copy the token and save it somewhere safe! You won't see it again.

When you push code to GitHub later, use this token as your password.

We'll practice actually using git in Chapter 4. For now, you're all set up!

### 1.8 Installing Claude Code

Now for the main event: installing Claude Code itself!

#### Prerequisites

You need an Anthropic API key. If you don't have one yet:

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or sign in
3. Go to API Keys
4. Create a new key
5. Copy and save it securely

#### Installation

Install Claude Code via Homebrew:

```bash
brew install anthropics/claude/claude-code
```

#### Setting Up Authentication

Set your API key as an environment variable. Run this command (replace `your-api-key-here` with your actual key):

```bash
echo 'export ANTHROPIC_API_KEY="your-api-key-here"' >> ~/.zprofile
```

Then restart your terminal (close and reopen) for the change to take effect.

#### Verifying Installation

Type:

```bash
claude --version
```

You should see something like:

```
Claude Code version 0.5.0
```

Success! Claude Code is installed!

#### Understanding the Help Command

Type:

```bash
claude --help
```

This shows all available commands and options. Don't worry about understanding everything yet - we'll explore features gradually.

### 1.9 Chapter 1 Exercise: Your First Project Folder

Let's put everything together!

**Objective**: Create a project folder, navigate to it, create a file, and verify all tools work.

#### Steps

1. **Open terminal** (`Cmd + Space`, type "terminal", press Enter)

2. **Navigate to your Documents folder**:
```bash
cd ~/Documents
```

3. **Create a folder for learning**:
```bash
mkdir claude-code-learning
```

4. **Navigate into it**:
```bash
cd claude-code-learning
```

5. **Verify you're in the right place**:
```bash
pwd
```
Should show: `/Users/username/Documents/claude-code-learning`

6. **Create your first Python file**:
```bash
touch first_day.py
```

7. **Verify it was created**:
```bash
ls
```
You should see: `first_day.py`

8. **Open this folder in VS Code**:
```bash
code .
```

9. **In VS Code**, click on `first_day.py` in the left sidebar

10. **Write your first program**:
```python
print("I set up my development environment!")
print("I'm ready to learn Python and Claude Code!")
```

11. **Save the file** (`Cmd + S`)

12. **Run it from terminal** (in terminal, make sure you're in the `claude-code-learning` folder):
```bash
python3 first_day.py
```

You should see:
```
I set up my development environment!
I'm ready to learn Python and Claude Code!
```

**Congratulations!** You've:
- Navigated the terminal
- Created folders and files
- Written and run your first Python program
- Used VS Code

Take a moment to celebrate - this is a significant achievement!

### 1.10 Chapter 1 Checkpoint

Before moving on, make sure you can:

- [ ] Open and use the terminal confidently
- [ ] Navigate folders with `cd`, `ls`, and `pwd`
- [ ] Understand what Homebrew, Python, Git, and Claude Code are
- [ ] Have all tools installed and verified
- [ ] Create and run a simple Python program

If anything is unclear, go back and review. There's no rush! A strong foundation is crucial.

**Ready?** Let's meet Claude Code in the next chapter!

---

## Chapter 2: Your First Conversation with Claude Code

### 2.1 Starting Claude Code

Now comes the exciting part: having your first conversation with an AI!

#### Starting a Session

In your terminal, navigate to your learning folder:

```bash
cd ~/Documents/claude-code-learning
```

Then start Claude Code:

```bash
claude
```

You'll see Claude's welcome message and prompt. It looks something like:

```
╭─ Claude Code ─────────────────────────────────╮
│ Claude Sonnet 4.5                             │
│ Interactive AI coding assistant               │
╰───────────────────────────────────────────────╯

You:
```

You're now talking directly to Claude! The "You:" prompt is where you type your message.

#### Your First Prompt

Let's start simple. Type this and press Enter:

```
Hello! I'm brand new to programming. Can you explain what a variable is in Python?
```

Claude will respond with an explanation. Read it carefully! Claude's responses are designed to be educational and clear.

#### Exiting Claude Code

When you want to stop the conversation, type:

```
exit
```

Or press `Ctrl + D`.

### 2.2 Understanding Claude's Responses

Let's analyze what makes a good Claude Code conversation:

#### Claude's Teaching Style

Claude will:
- **Explain concepts clearly** in plain English
- **Provide examples** with code you can try
- **Answer follow-up questions** patiently
- **Adapt to your level** - it knows you're a beginner

#### How to Read Responses

Claude's responses include:
- **Explanatory text** - read this carefully to understand concepts
- **Code blocks** - examples you can run (they'll be syntax-highlighted)
- **Step-by-step instructions** - follow these in order

#### Following Along

Always try the examples Claude provides! Reading about code is different from writing it yourself. Open VS Code, create a new file, and experiment with what Claude teaches.

### 2.3 Claude Code's Tools

Here's where Claude Code becomes truly powerful: it can interact with your computer.

#### What Tools Are Available?

Claude has access to tools like:
- **Read**: Read files on your computer
- **Write**: Create new files
- **Edit**: Modify existing files
- **Bash**: Run terminal commands
- **Glob**: Find files matching patterns
- **Grep**: Search file contents
- **WebSearch**: Search the internet
- And more!

When Claude wants to use a tool, it will ask for your permission (by default).

#### Understanding Permissions

When Claude wants to use a tool, you'll see a message like:

```
Claude wants to use the Write tool to create hello.py
Allow? [y/n/always/never]
```

Your options:
- `y` - Yes, this one time
- `n` - No, don't do this
- `always` - Yes, and don't ask again for Write tool
- `never` - Never allow this tool

For learning, `y` is usually safe. We'll cover permission modes in detail later.

#### Why Does Claude Need Tools?

Without tools, Claude can only talk to you. With tools, Claude can:
- Create files for you
- Run your code and show you the output
- Find bugs in existing code
- Set up project structures
- And much more!

Think of it like this: Claude's brain is the AI. Tools are its hands to help you.

### 2.4 Your First Claude-Created File

Let's have Claude create your first Python file!

#### The Prompt

Start Claude again:

```bash
claude
```

Then type:

```
I'm learning Python. Can you create a file called "hello.py" that prints a friendly greeting, then explain what each line does?
```

#### What Happens

1. Claude will explain what it's going to do
2. It will ask permission to use the Write tool
3. Type `y` and press Enter
4. Claude creates the file and explains each line

#### Examining the File

Let's look at what Claude created. In a new terminal window (or after exiting Claude), run:

```bash
cat hello.py
```

The `cat` command prints file contents to the terminal.

You might see something like:

```python
# My first Python program
print("Hello! Welcome to Python programming!")
print("This is exciting!")
```

#### Running the File

Execute it:

```bash
python3 hello.py
```

You should see:

```
Hello! Welcome to Python programming!
This is exciting!
```

It works! Claude just created a working program for you.

#### Understanding the Code

Let's break down what Claude created:

```python
# My first Python program
```

Lines starting with `#` are **comments**. Python ignores them. They're notes for humans reading the code.

```python
print("Hello! Welcome to Python programming!")
```

`print()` is a **function** that displays text. The text goes inside quotes. This is called a **string**.

### 2.5 Learning to Prompt Effectively

Getting good answers from Claude is an skill. Let's learn how!

#### Being Specific vs. Vague

**Vague prompt**:
```
Help me with Python
```

Claude doesn't know what you need. Help with what? Installation? A specific concept? Debugging?

**Specific prompt**:
```
I'm learning Python for the first time. Can you explain what loops are and show me a simple example using a for loop to count from 1 to 10?
```

Much better! Claude knows:
- Your level (beginner)
- What you want to learn (loops)
- What kind of example you want (counting 1-10)

#### Breaking Down Complex Requests

Instead of:
```
Create a complete calculator app with all features
```

Try:
```
I want to create a simple calculator. Let's start with just addition. Can you show me how to ask the user for two numbers and add them together?
```

Start simple, build up gradually.

#### Asking for Explanations

Always ask Claude to explain! Good prompts include:
- "Can you explain..."
- "Why does this work..."
- "What does X mean..."
- "Can you walk me through..."

Example:
```
I see the code uses 'def'. Can you explain what that word means and why we need it?
```

#### Requesting Examples

Claude's explanations are great, but examples make concepts concrete:

```
Can you show me three different examples of using if statements?
```

```
Can you give me a real-world analogy for what a function does?
```

#### Common Prompt Patterns for Learning

Here are templates you can use:

**Learning a new concept**:
```
I'm learning about [CONCEPT]. Can you explain it in simple terms, then show me a practical example?
```

**Understanding existing code**:
```
Can you explain this code line by line? [paste code]
```

**Debugging**:
```
This code isn't working: [paste code]. Can you help me understand why and fix it?
```

**Practice problems**:
```
Can you give me a beginner-friendly practice exercise for [CONCEPT]?
```

**Building something**:
```
I want to build [PROJECT]. Can we start with the simplest version? What should we do first?
```

### 2.6 Chapter 2 Exercise: Hello World with Claude

Let's practice everything you've learned!

#### Objective

Have Claude create a personalized "hello world" program, explain it to you, then modify it together.

#### Steps

1. **Start Claude in your learning folder**:
```bash
cd ~/Documents/claude-code-learning
claude
```

2. **Give Claude this prompt**:
```
I'm learning Python. Can you:
1. Create a file called greetings.py
2. Write a program that prints three messages about why I'm excited to learn programming
3. Explain each line to me
4. Show me how to run it
```

3. **Follow Claude's instructions**. Allow the tools it needs.

4. **After Claude explains**, ask a follow-up question:
```
Can you show me how to add more print statements to include my name?
```

5. **Have Claude modify the file**. It will use the Edit tool.

6. **Run the program** again to see your changes:
```bash
python3 greetings.py
```

7. **Ask more questions**! Try these:
- "What happens if I forget the closing quote?"
- "Can I print numbers as well as text?"
- "What's the difference between single quotes and double quotes?"

#### Reflection

After this exercise, think about:
- How did Claude explain things?
- Were the explanations clear?
- What questions did you have?
- Did you understand the code Claude wrote?

Remember: there are no stupid questions. Claude is here to help you learn.

### 2.7 Tips for Productive Claude Conversations

#### 1. Start Fresh When Stuck

If you're confused, it's okay to exit and start a new conversation. Each conversation is independent.

#### 2. Break Learning Into Sessions

Don't try to learn everything in one sitting. A focused 30-minute session is better than an unfocused 3-hour marathon.

#### 3. Save Useful Code

When Claude creates something helpful, save it! You can reference these examples later.

#### 4. Experiment

Try changing things in the code Claude writes. See what happens! Breaking things is part of learning.

#### 5. Use Claude as a Dictionary

When you see an unfamiliar term or concept, ask Claude immediately:
```
What does "syntax" mean in programming?
```

### 2.8 Chapter 2 Checkpoint

Before continuing, make sure you:

- [ ] Can start and exit Claude Code
- [ ] Understand how to prompt Claude effectively
- [ ] Know what tools are and why Claude needs them
- [ ] Have successfully created files with Claude's help
- [ ] Feel comfortable asking Claude questions

**Great work!** You're now ready to learn Python itself. In the next chapter, Claude becomes your Python tutor.

---

## Chapter 3: Python Fundamentals with Claude as Tutor

### 3.1 Learning Strategy

This chapter teaches you Python basics, but you won't learn by just reading. You'll learn by **doing**, with Claude as your guide.

#### The Learning Cycle

For each concept, follow this pattern:

1. **Explain**: Ask Claude to explain the concept
2. **Example**: Have Claude show you an example
3. **Practice**: Write code yourself (not just copy Claude's)
4. **Check**: Have Claude review your code

This is called **active learning**, and it's the most effective way to learn programming.

#### Using Your Practice Environment

Create a dedicated practice file for this chapter:

```bash
cd ~/Documents/claude-code-learning
touch python_practice.py
code python_practice.py
```

Keep this file open in VS Code as you work through the chapter.

#### Running Your Code

After writing code, run it:

```bash
python3 python_practice.py
```

Make this a habit: write, save, run, see results.

### 3.2 Variables and Data Types

#### Learning with Claude

Start Claude and try this prompt:

```
I'm learning Python variables for the first time. Can you:
1. Explain what a variable is using a real-world analogy
2. Show me how to create a few different types of variables
3. Create a practice file with examples I can experiment with
```

Claude will explain that a variable is like a labeled box that stores information. The name is the label, and the content is what's stored inside.

#### Basic Variable Types

After Claude explains, here are the core types to know:

**Strings** (text):
```python
name = "John"
message = "Hello, world!"
```

**Integers** (whole numbers):
```python
age = 25
year = 2024
```

**Floats** (decimal numbers):
```python
price = 19.99
temperature = 98.6
```

**Booleans** (True/False):
```python
is_student = True
is_raining = False
```

#### Try This Now

In your `python_practice.py` file, create variables about yourself:

```python
# Information about me
my_name = "Your Name"
my_age = 25
my_height = 5.9
loves_learning = True

# Print them out
print("My name is", my_name)
print("I am", my_age, "years old")
```

Run it and see what happens!

#### Ask Claude

Now ask Claude:

```
I created variables about myself. Can you show me other ways to print them, like putting them inside sentences?
```

Claude will teach you about **f-strings**, a powerful way to format text:

```python
print(f"My name is {my_name} and I am {my_age} years old")
```

#### Practice Exercise

**Challenge**: Create variables for a favorite book (title, author, year published, rating out of 10). Print them in a formatted way.

Have Claude check your work:
```
Here's my code for the book exercise: [paste code]
Can you review it and suggest improvements?
```

### 3.3 Strings and String Operations

#### What Are Strings?

Strings are sequences of characters (text). They're fundamental in programming.

#### Ask Claude

```
Can you teach me about string operations in Python? Show me how to:
1. Combine strings together
2. Repeat strings
3. Check the length of a string
4. Change uppercase/lowercase
```

Claude will show you operations like:

```python
# Combining (concatenation)
first_name = "John"
last_name = "Doe"
full_name = first_name + " " + last_name  # "John Doe"

# Repeating
laugh = "ha" * 3  # "hahaha"

# Length
message = "Hello"
length = len(message)  # 5

# Changing case
shout = message.upper()  # "HELLO"
whisper = message.lower()  # "hello"
```

#### String Methods

Strings have built-in **methods** (functions that belong to strings). Ask Claude:

```
What are string methods? Can you show me the most useful ones for beginners?
```

Common methods:
```python
text = "  Hello, World!  "

text.strip()  # Remove spaces from ends: "Hello, World!"
text.replace("World", "Python")  # "  Hello, Python!  "
text.split(",")  # Split into list: ["  Hello", " World!  "]
```

#### Try This Now

Create a Mad Libs-style program with Claude:

```
Can you help me create a simple Mad Libs program? It should ask for a few words (noun, verb, adjective) and then print a silly sentence using them.
```

### 3.4 Numbers and Math

#### Basic Math Operations

Python can be used as a calculator:

```python
# Basic operations
addition = 5 + 3        # 8
subtraction = 10 - 4    # 6
multiplication = 6 * 7  # 42
division = 20 / 4       # 5.0 (always gives float)
floor_division = 20 // 3  # 6 (rounds down)
remainder = 20 % 3      # 2 (modulo - gives remainder)
exponent = 2 ** 3       # 8 (2 to the power of 3)
```

#### Integers vs Floats

Ask Claude:

```
What's the difference between integers and floats in Python? When should I use each?
```

Key insight: integers are whole numbers, floats have decimals. Python automatically handles conversions in most cases.

#### Common Math Gotchas

Try this code:

```python
print(0.1 + 0.2)
```

Surprise! It prints `0.30000000000000004`, not `0.3`. This is a computer quirk with decimal numbers. Ask Claude why this happens!

#### Building a Calculator

Work with Claude to build a simple calculator:

```
Let's build a basic calculator together. Start with a program that:
1. Asks the user for two numbers
2. Adds them together
3. Prints the result
```

Claude will teach you about `input()` for getting user input:

```python
num1 = input("Enter first number: ")
num2 = input("Enter second number: ")

# Need to convert strings to numbers!
result = int(num1) + int(num2)
print(f"The sum is {result}")
```

Notice `int()` - it converts text to numbers.

### 3.5 Lists and Basic Data Structures

#### What Are Lists?

A **list** is a collection of items in order. Think of it like a shopping list or playlist.

Ask Claude:

```
Explain Python lists to me like I'm five. Then show me how to create and use them.
```

#### Creating and Using Lists

```python
# Creating lists
fruits = ["apple", "banana", "orange"]
numbers = [1, 2, 3, 4, 5]
mixed = ["hello", 42, True]  # Lists can mix types!

# Accessing items (counting starts at 0!)
first_fruit = fruits[0]  # "apple"
second_fruit = fruits[1]  # "banana"

# Changing items
fruits[0] = "pear"  # Now ["pear", "banana", "orange"]

# Adding items
fruits.append("grape")  # Adds to end

# Length
how_many = len(fruits)
```

#### Zero-Based Indexing

**Important concept**: In programming, counting starts at 0, not 1!

```python
fruits = ["apple", "banana", "orange"]
#         0        1         2
```

This confuses everyone at first. Ask Claude for more examples if needed!

#### Try This Now

Create a list of your five favorite movies. Then:
1. Print the first movie
2. Print the last movie (hint: use index -1)
3. Add a new movie
4. Print the whole list

### 3.6 Conditionals (if/else)

#### Making Decisions in Code

Programs need to make decisions. That's where **conditionals** come in.

Ask Claude:

```
Teach me about if statements in Python. Start with a simple example, then show me more complex ones.
```

#### Basic If Statement

```python
age = 18

if age >= 18:
    print("You can vote!")
```

**Important**: Notice the indentation (spaces at the start of the line). Python uses indentation to know what code belongs to the if statement!

#### If/Else

```python
temperature = 75

if temperature > 80:
    print("It's hot!")
else:
    print("It's nice outside")
```

#### If/Elif/Else

For multiple conditions:

```python
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")
```

`elif` is short for "else if".

#### Comparison Operators

```python
==   # Equal to
!=   # Not equal to
>    # Greater than
<    # Less than
>=   # Greater than or equal to
<=   # Less than or equal to
```

#### Try This Now

Build a simple program with Claude:

```
Help me create a program that asks for the user's age and then prints different messages depending on whether they're a child (under 13), teen (13-19), or adult (20+)
```

### 3.7 Loops (for and while)

#### What Are Loops?

**Loops** repeat code multiple times. Essential for programming!

#### For Loops

Used when you know how many times to repeat:

```python
# Print numbers 0 through 4
for i in range(5):
    print(i)

# Loop through a list
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"I like {fruit}")
```

Ask Claude:

```
Explain Python for loops with several different examples. What's the range() function?
```

#### While Loops

Used when you repeat until a condition becomes false:

```python
count = 0
while count < 5:
    print(count)
    count = count + 1  # Same as: count += 1
```

**Warning**: If the condition never becomes false, the loop runs forever! This is called an **infinite loop**.

#### Breaking Out of Loops

```python
# Stop when we find what we're looking for
for number in range(100):
    if number == 42:
        print("Found it!")
        break  # Exits the loop immediately
```

#### Try This Now

Practice with Claude:

```
Give me three practice exercises for for loops:
1. Easy (print a simple pattern)
2. Medium (loop through a list and do something)
3. Challenging (nested loop - a loop inside a loop)
```

### 3.8 Functions

#### What Are Functions?

**Functions** are reusable blocks of code. Think of them as recipes - you write the recipe once, then follow it many times.

Ask Claude:

```
Explain functions in Python using a cooking analogy. Then show me how to create and use them.
```

#### Defining Functions

```python
def greet():
    print("Hello!")
    print("Welcome to Python!")

# Call (use) the function
greet()
```

`def` means "define a function".

#### Functions with Parameters

Parameters let you pass information into functions:

```python
def greet_person(name):
    print(f"Hello, {name}!")
    print("Welcome to Python!")

greet_person("Alice")  # Prints: Hello, Alice!
greet_person("Bob")    # Prints: Hello, Bob!
```

#### Functions that Return Values

Functions can calculate something and give it back:

```python
def add_numbers(a, b):
    result = a + b
    return result

sum = add_numbers(5, 3)  # sum is now 8
print(sum)
```

#### Why Functions Matter

Functions help you:
- **Avoid repetition**: Write code once, use it many times
- **Organize code**: Break big problems into smaller pieces
- **Make code readable**: Good function names explain what code does

#### Try This Now

Build functions with Claude:

```
Help me create these three functions:
1. calculate_area(length, width) - returns the area of a rectangle
2. is_even(number) - returns True if number is even, False if odd
3. greet_user(name, time_of_day) - prints a greeting like "Good morning, Alice!"

Then create code that uses all three functions.
```

### 3.9 Chapter 3 Exercise: Command-Line Calculator

Now let's combine everything you've learned!

#### Objective

Build a command-line calculator with Claude's guidance that demonstrates variables, input, conditionals, loops, and functions.

#### The Challenge

Work with Claude using this prompt:

```
I want to build a command-line calculator that:
1. Shows a menu of operations (add, subtract, multiply, divide)
2. Asks the user to choose an operation
3. Asks for two numbers
4. Performs the calculation using functions
5. Prints the result
6. Asks if they want to do another calculation
7. Repeats until they choose to quit

Can we build this step by step? Start with just addition, then we'll add more features.
```

#### Building Incrementally

Don't try to build everything at once! With Claude:

1. **First**: Get addition working
2. **Second**: Add the other operations
3. **Third**: Add the menu
4. **Fourth**: Add the loop to repeat
5. **Fifth**: Add error handling (what if user enters invalid input?)

Ask Claude to explain each step before you move to the next.

#### Sample Interaction

When finished, your calculator should work like:

```
=== Calculator ===
1. Add
2. Subtract
3. Multiply
4. Divide
5. Quit

Choose an operation: 1
Enter first number: 5
Enter second number: 3
Result: 8

Do another calculation? (y/n): n
Goodbye!
```

#### Reflection

After completing this:
- Review the code with Claude. Ask it to explain any parts you don't understand.
- Try adding a new feature (maybe square root or exponents)
- Think about how each Python concept (variables, functions, loops, etc.) contributed to the program

### 3.10 Chapter 3 Checkpoint

Congratulations! You've learned the fundamentals of Python. Before moving on, verify you understand:

- [ ] Variables and data types (strings, numbers, booleans)
- [ ] String operations and methods
- [ ] Math operations
- [ ] Lists and indexing
- [ ] If/elif/else conditionals
- [ ] For loops and while loops
- [ ] Functions (defining, parameters, return values)
- [ ] Getting user input with input()
- [ ] Converting between types (int(), str(), float())

#### Self-Assessment

For each topic, ask yourself:
- Can I explain this concept simply?
- Can I write code using this concept without looking at examples?
- Do I understand when to use this?

If any topic feels shaky, spend more time with Claude reviewing it. There's no rush! Solid fundamentals make everything else easier.

**You're doing great!** You now know enough Python to build useful programs. In the next part, we'll level up your skills and dive deeper into Claude Code's features.

---

# Part 2: Intermediate Skills

> **Goal**: Build confidence with Python and understand Claude Code's advanced features

---

## Chapter 4: Working with Files and the Terminal

### 4.1 File Operations in Python

Programs often need to save and load data. That's where file operations come in.

#### Reading Text Files

Ask Claude:

```
Teach me how to read files in Python. Show me the proper way using "with" statements.
```

Basic file reading:

```python
# Read entire file
with open("myfile.txt", "r") as file:
    content = file.read()
    print(content)

# Read line by line
with open("myfile.txt", "r") as file:
    for line in file:
        print(line.strip())  # strip() removes extra whitespace
```

The `with` statement automatically closes the file when done - very important!

#### Writing to Files

```python
# Write to a file (overwrites existing content)
with open("output.txt", "w") as file:
    file.write("Hello, file!\n")
    file.write("This is line 2\n")

# Append to a file (adds to end)
with open("output.txt", "a") as file:
    file.write("This is added to the end\n")
```

Modes:
- `"r"` - Read (file must exist)
- `"w"` - Write (creates new file or overwrites existing)
- `"a"` - Append (adds to end of file)

#### Understanding File Paths

Files can be specified with:

**Relative paths** (from current directory):
```python
open("data.txt")  # In current folder
open("subfolder/data.txt")  # In a subfolder
```

**Absolute paths** (complete path):
```python
open("/Users/username/Documents/data.txt")
```

Ask Claude about the best practices for file paths!

#### Error Handling with Files

What if a file doesn't exist? Your program crashes! Use error handling:

```python
try:
    with open("might_not_exist.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File doesn't exist!")
```

#### Try This Now

Create a program with Claude's help:

```
Help me create a program that:
1. Asks the user to write a short journal entry
2. Saves it to a file called journal.txt with a timestamp
3. Has another function that reads and displays all journal entries
```

### 4.2 Terminal Confidence Building

Time to become comfortable with the terminal! These commands are essential for developers.

#### Essential File Commands

**Copy files**:
```bash
cp source.txt destination.txt
```

**Move/rename files**:
```bash
mv oldname.txt newname.txt
mv file.txt ~/Documents/  # Move to different folder
```

**Remove files** (careful - no undo!):
```bash
rm file.txt
```

**Create directory**:
```bash
mkdir new_folder
```

**Remove directory**:
```bash
rmdir empty_folder  # Only works if empty
rm -r folder_with_stuff  # Removes folder and contents (CAREFUL!)
```

#### Finding Files

**Find files by name**:
```bash
find . -name "*.py"  # Find all Python files in current directory and subdirectories
```

**Search file contents**:
```bash
grep "hello" *.txt  # Find "hello" in all txt files
```

#### Combining Commands with Pipes

The pipe `|` sends output from one command to another:

```bash
# List files and search for Python files
ls -la | grep ".py"

# Count lines in all Python files
cat *.py | wc -l
```

#### Useful Shortcuts

- `Tab` - Autocomplete file/folder names
- `Up arrow` - Previous command
- `Ctrl + C` - Cancel current command
- `Ctrl + A` - Jump to start of line
- `Ctrl + E` - Jump to end of line
- `Ctrl + R` - Search command history

#### Try This Now

Practice these exercises in terminal:

1. Create a folder called `practice`
2. Create three empty files in it
3. Copy one file to your home directory
4. Rename one file
5. Delete one file
6. List everything to verify

### 4.3 Working with Python Packages

Python's power comes from its ecosystem of packages (libraries) that others have written.

#### What is pip?

**pip** is Python's package installer. It downloads and installs packages from the Python Package Index (PyPI).

Check if pip is installed:
```bash
pip3 --version
```

#### Installing Packages

```bash
pip3 install requests  # Popular package for making web requests
```

#### Using Installed Packages

```python
import requests

response = requests.get("https://api.github.com")
print(response.status_code)  # 200 means success
```

#### Virtual Environments (Basic)

Ask Claude:

```
Explain Python virtual environments. Why do I need them and how do I use them?
```

Quick version:

```bash
# Create a virtual environment
python3 -m venv myenv

# Activate it
source myenv/bin/activate  # On Mac/Linux

# Now pip installs only affect this environment
pip install requests

# Deactivate when done
deactivate
```

Virtual environments keep project dependencies separate. We'll use them more later!

#### Try This Now

With Claude's help:

```
Help me install the "colorama" package and create a program that prints colored text to the terminal.
```

### 4.4 Git Fundamentals

Now let's actually use git to track your code!

#### Creating a Repository

Navigate to a project folder:
```bash
cd ~/Documents/claude-code-learning
```

Initialize git:
```bash
git init
```

This creates a hidden `.git` folder that tracks changes.

#### The Basic Git Workflow

1. **Check status**:
```bash
git status
```

Shows what files changed, what's staged for commit, etc.

2. **Stage files** (prepare to save):
```bash
git add filename.py  # Add specific file
git add .  # Add all changed files
```

3. **Commit** (save snapshot):
```bash
git commit -m "Add calculator program"
```

The `-m` flag adds a message describing what changed.

4. **View history**:
```bash
git log
```

Shows all commits. Press `q` to exit.

#### Understanding the Staging Area

Git has three "areas":

1. **Working directory**: Your actual files
2. **Staging area**: Files ready to commit (after `git add`)
3. **Repository**: Committed snapshots

Think of it like:
- Working directory = rough draft
- Staging area = final draft
- Repository = published book

#### Ignoring Files

Create a `.gitignore` file to tell git what to ignore:

```
# In .gitignore file
__pycache__/
*.pyc
.env
.DS_Store
```

These are typically temporary files, secrets, or system files you don't want to track.

#### Try This Now

Practice the git workflow:

1. Create a new Python file with a simple program
2. Run `git status` - see it's untracked
3. Run `git add filename.py`
4. Run `git status` - see it's staged
5. Run `git commit -m "Your message"`
6. Run `git log` - see your commit!

### 4.5 Working with GitHub

Now let's push your code to GitHub!

#### Creating a Repository on GitHub

1. Go to github.com
2. Click the "+" in top right → "New repository"
3. Name it "claude-code-learning"
4. Don't initialize with README (we already have local code)
5. Click "Create repository"

#### Connecting Local and Remote

GitHub shows you commands to run. They look like:

```bash
git remote add origin https://github.com/yourusername/claude-code-learning.git
git branch -M main
git push -u origin main
```

**What these do**:
- `remote add origin` - Connects your local repo to GitHub
- `branch -M main` - Names your branch "main"
- `push -u origin main` - Uploads your code to GitHub

When prompted for password, use your Personal Access Token (from Chapter 1.7).

#### The Push/Pull Workflow

After initial setup, your workflow is:

```bash
# Make changes to your code
# ...

# Stage and commit
git add .
git commit -m "Describe your changes"

# Push to GitHub
git push
```

To get changes from GitHub (if working on multiple computers):
```bash
git pull
```

#### Cloning Repositories

To download someone else's repository:

```bash
git clone https://github.com/username/repository.git
```

This creates a folder with all their code!

#### Try This Now

Complete the GitHub workflow:

1. Create a GitHub repository
2. Push your local code to it
3. Visit github.com and see your code online!
4. Make a change locally, commit, and push again
5. Refresh GitHub - see the new commit

### 4.6 Chapter 4 Exercise: File Processing Program

Let's combine file operations, Python skills, and git!

#### Objective

Create a program that reads a text file, processes it in some way, writes results to a new file, and track it with git.

#### The Challenge

Work with Claude:

```
Help me create a program that:
1. Reads a text file of words (one per line)
2. Counts how many times each word appears
3. Writes the results to a new file, sorted by frequency
4. Handles errors gracefully (missing file, etc.)

Let's build it step by step and commit our progress to git as we go.
```

#### Git Workflow Practice

As you build:

1. After getting basic file reading working:
```bash
git add .
git commit -m "Add file reading functionality"
```

2. After adding word counting:
```bash
git add .
git commit -m "Add word counting logic"
```

3. After adding file writing:
```bash
git add .
git commit -m "Add output file generation"
```

4. After adding error handling:
```bash
git add .
git commit -m "Add error handling for missing files"
```

5. Finally:
```bash
git push
```

#### Sample Input File (words.txt)

```
apple
banana
apple
cherry
banana
apple
```

#### Expected Output

```
apple: 3
banana: 2
cherry: 1
```

#### Bonus Challenges

After completing the basic version, try adding:
- Support for multiple input files
- Option to sort alphabetically instead of by frequency
- Command-line arguments to specify input/output files

Ask Claude for help with any of these!

### 4.7 Chapter 4 Checkpoint

You've leveled up significantly! Make sure you can:

- [ ] Read from and write to files in Python
- [ ] Use try/except for error handling
- [ ] Navigate and manipulate files in terminal
- [ ] Use pipes and grep to search
- [ ] Install Python packages with pip
- [ ] Understand basic virtual environments
- [ ] Use git: init, add, commit, log, status
- [ ] Push and pull from GitHub
- [ ] Clone repositories

You now have professional developer skills! These tools are used every day by programmers worldwide.

**Up next**: Deep dive into Claude Code's powerful features.

---

## Chapter 5: Introduction to Claude Code Features

### 5.1 Understanding Context Windows

This is a crucial concept for using Claude Code effectively.

#### What is a Context Window?

Ask Claude:

```
Explain context windows in simple terms. Why do you sometimes "forget" things from earlier in our conversation?
```

The key insight: Claude can only "see" a limited amount of text at once (the context window). Think of it like short-term memory - you can remember the recent conversation, but not everything from an hours-long discussion.

#### Why It Matters

As conversations get longer:
- Claude might forget code from earlier
- Responses can become less relevant
- You're using more tokens (which costs money)

#### The /compact Command

When conversations get long, use:

```
/compact
```

This summarizes the conversation, keeping important information but reducing token usage.

#### Best Practices

- **Start fresh** for unrelated tasks (just type `exit` and start a new `claude` session)
- **Be specific** about what files/code you're referring to
- **Use /compact** when conversations feel "drifty"
- **Reference file names** explicitly instead of saying "that file from earlier"

#### Try This Now

Have a long conversation with Claude about a Python concept, then use `/compact`. Notice how the conversation context is preserved but compressed.

### 5.2 Claude Code's Built-in Tools Deep Dive

Let's explore the tools that make Claude Code powerful.

#### Read Tool

Claude uses this to read files on your computer.

Example conversation:
```
Can you read my calculator.py file and suggest improvements?
```

Claude will:
1. Ask permission to use Read
2. Read the file
3. Analyze it
4. Suggest improvements

#### Write Tool

Creates new files.

```
Create a file called config.json with some example configuration settings for a web app.
```

Claude will generate the content and create the file.

#### Edit Tool

Modifies existing files precisely.

```
In calculator.py, can you add error handling for division by zero?
```

Claude will:
1. Read the current file
2. Make specific changes
3. Show you what changed

#### Glob Tool

Finds files matching patterns.

```
Show me all Python files in this directory and subdirectories.
```

Claude uses glob patterns like `**/*.py`.

#### Grep Tool

Searches file contents.

```
Find all files that import the requests library.
```

Claude searches your codebase for the pattern.

#### Bash Tool

Runs terminal commands.

```
Can you create a new directory called "tests" and show me what files are in the current directory?
```

Claude will run:
```bash
mkdir tests
ls -la
```

#### WebSearch and WebFetch

Claude can search the internet and fetch web pages!

```
What are the current best practices for Python error handling? Search the web for recent information.
```

Useful for:
- Up-to-date information (Claude's training data has a cutoff)
- Documentation for new libraries
- Current trends and standards

#### Try This Now

Create a small project and practice using different tools:

```
I'm starting a new project for a simple to-do list app. Can you:
1. Create a project structure with folders for src, tests, and docs
2. Create a main.py file with basic structure
3. Create a README.md file explaining the project
4. Search the web for Python best practices for CLI apps
5. Show me all files you created
```

### 5.3 Working with CLAUDE.md Files

**CLAUDE.md** is a special file that gives Claude context about your project.

#### What is CLAUDE.md?

It's a markdown file in your project root that contains:
- Project overview and goals
- Architecture decisions
- Coding conventions
- Setup instructions
- Anything you want Claude to remember

Think of it as a project briefing document for Claude.

#### Creating a CLAUDE.md

Ask Claude:

```
Can you create a CLAUDE.md file for my calculator project that explains:
- What the project does
- The file structure
- How to run it
- Any special conventions I'm using
```

#### Example CLAUDE.md

```markdown
# Calculator Project

## Overview
Simple command-line calculator with basic operations.

## Structure
- `calculator.py` - Main program logic
- `operations.py` - Mathematical operation functions
- `utils.py` - Helper utilities

## Running
```bash
python3 calculator.py
```

## Conventions
- All functions have docstrings
- Error handling for invalid input
- Functions return rather than print when possible
```

#### When to Update CLAUDE.md

Update it when:
- Project structure changes
- You make architectural decisions
- You establish new conventions
- You want Claude to remember specific context

#### Try This Now

Create a CLAUDE.md for your learning folder:

```
Create a CLAUDE.md file for my claude-code-learning project that documents:
- The purpose (learning Python and Claude Code)
- The different practice files and what they're for
- My progress so far
```

In future conversations, Claude will automatically read this file and understand your project context better!

### 5.4 Slash Commands

Claude Code has built-in commands starting with `/`.

#### Discovering Commands

Type:
```
/help
```

This shows all available commands.

#### Useful Commands

**/compact** - Compress conversation context (covered earlier)

**/agents** - Manage subagents (covered in Chapter 8)

**/clear** - Clear the screen

**/version** - Show Claude Code version

**/settings** - View and modify settings

#### Creating Custom Commands

You can create custom slash commands! Ask Claude:

```
How do I create custom slash commands in Claude Code? Can you show me an example?
```

Custom commands are defined in your settings file and can run scripts or templates.

### 5.5 Session Management

Claude Code supports continuing conversations across terminal sessions.

#### Continuing the Last Session

Instead of starting fresh:

```bash
claude -c
```

The `-c` flag continues your most recent conversation.

#### Resuming Specific Sessions

Each conversation has an ID. To resume a specific session:

```bash
claude -r <session-id>
```

To find session IDs:
```bash
claude --list-sessions
```

#### When to Use Each

- **Fresh session** (`claude`): New unrelated task
- **Continue** (`claude -c`): Quick follow-up to recent conversation
- **Resume** (`claude -r`): Going back to a specific project after working on others

#### Try This Now

1. Start a conversation with Claude about one project
2. Exit with `exit`
3. Start a different conversation about something else
4. Exit
5. Continue the most recent conversation with `claude -c`
6. Notice how Claude remembers the context!

### 5.6 Chapter 5 Exercise: Multi-File Project

Build a more complex project using all of Claude Code's features.

#### Objective

Create a simple contact manager with multiple files, tracked with git, documented with CLAUDE.md.

#### The Challenge

```
Help me build a command-line contact manager with this structure:

contacts/
  ├── CLAUDE.md (project documentation)
  ├── main.py (entry point)
  ├── contact.py (Contact class)
  ├── storage.py (file operations)
  ├── ui.py (user interface functions)
  └── contacts.json (data file)

Features:
- Add new contacts (name, phone, email)
- List all contacts
- Search contacts by name
- Save/load from JSON file
- Clean menu interface

Let's build it piece by piece, committing as we go.
```

#### Building Process

1. **Project setup**: Create structure, CLAUDE.md
2. **Data model**: Build Contact class
3. **Storage**: File save/load functionality
4. **UI**: Menu and user interactions
5. **Integration**: Connect everything in main.py
6. **Testing**: Try all features
7. **Documentation**: Update CLAUDE.md with usage

Commit after each major piece!

#### Using Different Tools

As you build, Claude will use:
- **Write** for new files
- **Edit** for modifications
- **Read** to review code
- **Bash** to test the program
- **Glob/Grep** to find related code

Pay attention to how Claude uses tools. This teaches you when each tool is appropriate.

### 5.7 Chapter 5 Checkpoint

You now understand Claude Code deeply! Verify you can:

- [ ] Explain what context windows are and why they matter
- [ ] Use /compact to manage long conversations
- [ ] Understand all of Claude's main tools (Read, Write, Edit, etc.)
- [ ] Create and maintain CLAUDE.md files
- [ ] Use slash commands
- [ ] Continue and resume sessions with -c and -r
- [ ] Build multi-file projects with Claude's help

**Excellent progress!** You're now using Claude Code at an intermediate level. Next, we'll explore advanced concepts like LLMs, agents, and the Model Context Protocol.

---

# Part 3: Advanced Concepts

> **Goal**: Understand AI concepts and Claude Code's ecosystem

---

## Chapter 6: Understanding LLMs and Prompting

### 6.1 How LLMs Work (Simplified)

It's time to understand what's "under the hood" of Claude.

#### Pattern Recognition in Language

Ask Claude:

```
Explain how you (as an LLM) actually work. What happens when I send you a message? Keep it simple but accurate.
```

Key concepts Claude will explain:

**Training**: LLMs are trained on massive amounts of text from the internet, books, code, etc. They learn patterns in language:
- How words relate to each other
- Common structures in text
- Facts and reasoning patterns
- Code syntax and conventions

**Inference**: When you send a prompt, the LLM:
1. Converts your text to numbers (tokens)
2. Uses its neural network to predict the most likely next token
3. Repeats this process to generate a response
4. Converts tokens back to text

Think of it like an extremely sophisticated autocomplete that understands context deeply.

#### Tokens

Everything is broken into **tokens** (roughly 3/4 of a word). For example:
- "Hello world" = 2 tokens
- "Understanding" = 2 tokens (maybe "Under" + "standing")

Why this matters:
- Context windows are measured in tokens (not words or characters)
- API costs are based on tokens
- Longer words use more tokens

#### Training vs Inference

**Training** = Learning (done once by Anthropic)
**Inference** = Using what was learned (every time you chat)

You're not "teaching" Claude when you chat - you're providing context for inference.

#### Limitations

LLMs:
- Don't truly "understand" like humans do
- Can make mistakes with confidence
- Have a knowledge cutoff (don't know recent events)
- Can sometimes "hallucinate" (generate plausible but false information)
- Don't have memory between separate conversations

Understanding limitations helps you use LLMs effectively!

### 6.2 Why LLMs Make Mistakes

#### Common Mistake Types

Ask Claude:

```
What kinds of mistakes do you make? Be honest about your limitations.
```

**Hallucinations**: Sometimes Claude generates false information that sounds plausible.

Example: Asking about a made-up Python library - Claude might "explain" it as if it exists.

**Math errors**: While Claude can do basic math, complex calculations might be wrong. For precise math, write code!

**Recent information**: Claude's training data has a cutoff. It doesn't know events after that date.

**Misunderstanding context**: Sometimes Claude misinterprets what you're asking.

#### How to Minimize Mistakes

1. **Be specific**: Vague prompts lead to assumptions
2. **Verify important information**: Especially facts, numbers, and code
3. **Ask for step-by-step reasoning**: This improves accuracy
4. **Test code**: Don't assume code works - run it!
5. **Correct mistakes**: If Claude is wrong, tell it!

#### When Claude is Wrong

If Claude makes a mistake:

```
That's not quite right. Actually, [correct information]. Can you revise your answer?
```

Claude will learn from the correction within that conversation (but not permanently - remember, no memory between sessions!).

### 6.3 Effective Prompting Techniques

Becoming good at prompting is a valuable skill!

#### Chain of Thought Prompting

Ask Claude to "think out loud":

```
Explain step-by-step how to calculate the area of a circle, showing your reasoning at each step.
```

This produces more accurate results than:
```
What's the formula for circle area?
```

#### Few-Shot Learning

Provide examples of what you want:

```
I want you to summarize code in a specific format. Here are examples:

Code: print("hello")
Summary: Prints 'hello' to console

Code: x = 5 + 3
Summary: Adds 5 and 3, stores result in variable x

Now summarize this code:
for i in range(10):
    print(i)
```

Claude learns the pattern from your examples!

#### Being Specific and Clear

Compare:

**Vague**:
```
Make my code better
```

**Specific**:
```
Review my Python code for:
1. PEP 8 style compliance
2. Potential bugs
3. Performance improvements
4. Better variable names

Explain each suggestion and why it helps.
```

#### Iterative Refinement

Don't expect perfection on the first try. Refine:

1. **Initial prompt**: Get something working
2. **Refine**: "Can you make it more efficient?"
3. **Add features**: "Now add error handling"
4. **Polish**: "Add docstrings and comments"

This incremental approach works better than asking for everything at once.

#### System-Level Instructions

In longer projects, establish conventions early:

```
For this project:
- Use descriptive variable names
- Add docstrings to all functions
- Prefer list comprehensions over loops when readable
- Include type hints

Keep these conventions in mind as we build.
```

#### Try This Now

Practice advanced prompting with Claude:

```
I'm going to ask you to write a function, but I want you to:
1. First, explain your approach and why
2. Then write the code with detailed comments
3. Then provide 3 test cases
4. Finally, suggest one potential improvement

The function: calculate_fibonacci(n) - returns the nth Fibonacci number
```

Notice how the structured prompt produces a comprehensive response!

### 6.4 Context Management

Managing context is crucial for productive Claude sessions.

#### What Goes in the Context

Claude can see:
- All messages in the current conversation
- File contents it has read
- Tool outputs (command results, searches, etc.)

Claude cannot see:
- Files it hasn't explicitly read
- Previous conversations (unless you resume that specific session)
- Your screen or other programs

#### Token Budgets

Each model has a maximum context window:
- Claude Sonnet 4.5: 200,000 tokens (roughly 150,000 words)

This sounds like a lot, but in active coding sessions with multiple files, it adds up!

#### Strategies for Managing Context

**1. Reference files by name**:
```
In calculator.py, line 45, there's a bug...
```

Instead of:
```
In that file we were working on earlier...
```

**2. Use CLAUDE.md**:
Put important project context there instead of repeating it.

**3. Use /compact**:
Summarize long conversations.

**4. Start fresh when appropriate**:
If switching topics completely, exit and start a new session.

**5. Be selective about file reads**:
If your project has 100 files, don't ask Claude to read them all. Reference specific files you're working on.

#### Try This Now

Practice context management:

1. Start a conversation about one Python concept
2. Have Claude create some example files
3. Change topics completely to a different programming topic
4. Notice the conversation feels disjointed?
5. Exit and start fresh - much better!

### 6.5 Debugging with Claude as a Partner

Claude is an excellent debugging partner!

#### Reading Error Messages

When you get an error, include it in your prompt:

```
I'm getting this error when running my code:

Traceback (most recent call last):
  File "main.py", line 15, in <module>
    result = divide(10, 0)
  File "main.py", line 8, in divide
    return a / b
ZeroDivisionError: division by zero

Can you explain what this means and how to fix it?
```

Claude will:
1. Explain the error type
2. Show the exact location
3. Explain why it happened
4. Suggest fixes

#### Systematic Troubleshooting

Use Claude to work through problems methodically:

```
My program isn't producing the expected output. Let's debug it systematically:

1. First, can you review the logic in my calculate_average() function?
2. Then, let's add print statements to see what values we're getting
3. Finally, let's test with a simple example step by step
```

#### Learning from Mistakes

When Claude fixes a bug, ask:

```
Thanks for fixing that! Can you explain:
1. Why the bug occurred?
2. How to recognize this type of bug in the future?
3. How to prevent it?
```

This turns bugs into learning opportunities.

#### Try This Now

Debugging exercise with Claude:

```
I'm going to give you some intentionally buggy code. For each bug:
1. Identify the problem
2. Explain why it's wrong
3. Show the fix
4. Explain how to avoid this in the future

Here's the buggy code:

def get_average(numbers):
    total = 0
    for num in numbers
        total + num
    return total / len(numbers)

result = get_average([1, 2, 3, 4, 5])
print(f"Average: " + result)
```

(Multiple bugs here - can you spot them before Claude does?)

### 6.6 Chapter 6 Exercise: Debugging Challenge

Build a complex program intentionally, then practice debugging with Claude.

#### Objective

Create a program with some complexity, introduce bugs, then practice systematic debugging.

#### The Challenge

```
Let's create a simple quiz program together. After it works, we'll intentionally break it in different ways and practice debugging.

The program should:
1. Store quiz questions with multiple choice answers
2. Present questions one at a time
3. Keep score
4. Show results at the end

Build it first to make sure it works perfectly.
```

#### After It Works

Ask Claude to introduce bugs:

```
Now, introduce 3 different bugs:
1. One syntax error
2. One logic error
3. One runtime error that only happens with certain inputs

Don't tell me what they are yet! Let me try to find and fix them with your help.
```

#### Debugging Practice

Practice the systematic approach:

1. Run the program, observe the error
2. Read the error message carefully
3. Ask Claude for guidance (not just the answer!)
4. Form a hypothesis about the cause
5. Test your hypothesis
6. Fix and verify

### 6.7 Chapter 6 Checkpoint

You now understand how LLMs work and how to use them effectively! Verify:

- [ ] Understand how LLMs are trained and generate responses
- [ ] Know common types of LLM mistakes
- [ ] Can write effective prompts (chain of thought, few-shot, etc.)
- [ ] Understand token budgets and context management
- [ ] Can debug systematically with Claude's help
- [ ] Know how to turn bugs into learning opportunities

**Great work!** You now understand both Python programming and AI/LLM concepts. Next, we'll explore the Model Context Protocol and agents!

---

## Chapter 7: Introduction to MCP (Model Context Protocol)

### 7.1 What is MCP?

**MCP** (Model Context Protocol) allows Claude to connect to external tools and services beyond its built-in capabilities.

Ask Claude:

```
What is the Model Context Protocol? How does it extend what you can do?
```

#### Key Concept

Think of MCP as Claude's way of connecting to:
- Your filesystem (beyond basic operations)
- Databases
- APIs and web services
- Development tools (GitHub, Docker, etc.)
- Custom integrations you build

Without MCP: Claude has its built-in tools (Read, Write, Edit, etc.)

With MCP: Claude can integrate with unlimited external services!

#### The MCP Ecosystem

There's a growing ecosystem of **MCP servers** - small programs that expose specific functionality to Claude. Each server provides tools for a particular service.

Examples:
- **GitHub MCP server**: Create issues, PRs, review code
- **Filesystem MCP server**: Advanced file operations
- **Database MCP servers**: Query databases safely
- **Custom servers**: You can build your own!

### 7.2 Your First MCP Server

Let's install and use an MCP server!

#### Installing an MCP Server

The filesystem server is a good starting point:

```bash
claude mcp add filesystem
```

This command:
1. Installs the MCP server
2. Configures Claude to use it
3. Makes new tools available to Claude

#### Testing the Connection

Start Claude and ask:

```
What MCP servers do you have access to? Can you list the tools they provide?
```

Claude will tell you about the filesystem MCP server and its capabilities.

#### Using MCP Tools

The filesystem MCP server provides enhanced file operations. Try:

```
Using your filesystem MCP tools, can you show me a detailed tree view of my current directory?
```

Claude will use the MCP server's tools (which might be more powerful than its built-in tools).

### 7.3 Popular MCP Servers

Let's explore some useful MCP servers.

#### GitHub Integration

Install the GitHub MCP server:

```bash
claude mcp add github
```

You'll need to configure it with your GitHub token. Follow the prompts!

What you can do:
```
Using the GitHub MCP server, can you:
1. List my repositories
2. Show recent issues in my claude-code-learning repo
3. Create a new issue for a feature idea
```

#### Database Connections (Read-Only Example)

For learning, you might install a SQLite MCP server:

```bash
claude mcp add sqlite
```

Then interact with databases:

```
Connect to my database.db file and show me the schema (table structures).
```

**Important**: For production databases, use read-only credentials for safety!

#### Web APIs

Some MCP servers connect to web APIs:

```bash
claude mcp add weather  # Example - check actual availability
```

Then:

```
What's the current weather in San Francisco?
```

#### Finding More Servers

Browse the MCP registry:

```
Can you search the web for "MCP server registry" and show me what's available?
```

The registry lists community-built MCP servers for various services.

### 7.4 MCP Scopes

MCP servers can be configured at different levels.

#### Understanding Scopes

Ask Claude:

```
Explain the difference between user-level, project-level, and local MCP configurations.
```

**User scope**: Available in all your Claude sessions
```bash
claude mcp add github --scope user
```

**Project scope**: Only in the current project directory
```bash
claude mcp add sqlite --scope project
```

**Local scope**: Temporary, for this session only

#### Managing Configurations

View your MCP configurations:

```bash
claude mcp list
```

Remove an MCP server:

```bash
claude mcp remove github
```

#### Security Considerations

MCP servers can access:
- Your files
- External services (with your credentials)
- Network resources

**Best practices**:
- Only install MCP servers from trusted sources
- Use read-only credentials when possible
- Review what permissions each server needs
- Remove servers you're not using

### 7.5 Chapter 7 Exercise: GitHub Integration

Practice using MCP by integrating with GitHub!

#### Objective

Install the GitHub MCP server and use it to manage one of your repositories.

#### Prerequisites

- GitHub account with Personal Access Token
- At least one repository (like your claude-code-learning repo)

#### The Challenge

```
I've installed the GitHub MCP server. Help me use it to:

1. List all my repositories
2. Show the README of my claude-code-learning repository
3. Create a new issue titled "Add more practice exercises"
4. List all issues in the repository
5. Comment on the issue we just created

Walk me through each step and explain what's happening.
```

#### Going Further

If comfortable, try:

```
Can you create a new branch in my repository using the GitHub MCP server, then create a simple Python file on that branch?
```

This demonstrates how Claude + MCP can automate GitHub workflows!

### 7.6 Chapter 7 Checkpoint

MCP significantly expands Claude's capabilities! Make sure you:

- [ ] Understand what MCP is and why it's useful
- [ ] Can install MCP servers with `claude mcp add`
- [ ] Know about different scopes (user, project, local)
- [ ] Have installed and used at least one MCP server
- [ ] Understand security considerations
- [ ] Know where to find more MCP servers

**Excellent!** You've expanded Claude's capabilities beyond its built-in tools. Next: understanding and building agents!

---

## Chapter 8: Introduction to Agents and Subagents

### 8.1 What Are Agents?

This is where things get really interesting!

#### Defining Agents

Ask Claude:

```
Explain what "agents" mean in the context of Claude Code. How are they different from regular Claude conversations?
```

Key concepts:

**Interactive AI** (what you've been using):
- You send a message
- Claude responds
- You guide each step

**Autonomous Agents**:
- You give a high-level goal
- The agent works independently
- It uses tools, makes decisions, and completes tasks
- Reports back when done

Think of it like:
- Interactive: You're driving, Claude is the GPS
- Agent: You say the destination, Claude drives itself

#### Tool Use Capabilities

Agents can:
- Use multiple tools in sequence
- Make decisions about which tools to use
- Recover from errors
- Work on multi-step tasks autonomously

#### Use Cases for Agents

Agents are great for:
- Research tasks ("Find all Python files using deprecated functions")
- Code analysis ("Review this codebase and identify potential bugs")
- Automated workflows ("Create tests for all functions missing them")
- Complex multi-step operations

### 8.2 Built-in Subagents

Claude Code comes with specialized **subagents** for different tasks.

#### Explore Agent

Specialized in codebase exploration.

Used when you ask things like:
```
How does authentication work in this project?
```

Claude automatically delegates to the Explore agent, which:
- Searches for relevant files
- Reads and analyzes code
- Traces logic flows
- Reports findings

#### Plan Agent

Helps plan implementations before coding.

Used for:
```
I want to add user authentication. What's the best approach?
```

The Plan agent:
- Analyzes the existing codebase
- Researches best practices
- Proposes an implementation plan
- Considers tradeoffs

#### General-Purpose Agent

For tasks that don't fit other specialized agents.

Handles:
- Multi-file refactoring
- Complex builds
- Testing workflows
- General automation

#### When Claude Delegates Automatically

Claude automatically uses subagents for certain types of requests. You don't need to explicitly invoke them - Claude recognizes when a task needs autonomous work.

Examples that trigger subagents:
- "Find all TODO comments in my code"
- "Analyze the performance bottlenecks"
- "Plan how to add feature X"

### 8.3 Creating Your First Custom Subagent

Now let's build your own specialized agent!

#### Using the /agents Command

Type in a Claude session:

```
/agents
```

This opens the agent management interface.

#### Defining an Agent

Create a code review agent:

```
I want to create a custom subagent. Here's what it should do:

Name: python-style-checker
Description: Reviews Python code for PEP 8 style compliance and common beginner mistakes
Tools: Read, Glob, Grep (read-only)
Prompt instructions: When invoked, analyze Python files for:
- PEP 8 style violations
- Unclear variable names
- Missing docstrings
- Functions that are too long (>50 lines)
- Common beginner mistakes (mutable default arguments, etc.)

Provide specific line numbers and suggestions.

Can you help me create this agent?
```

Claude will guide you through the agent creation process.

#### Testing Your Agent

Once created, use it:

```
/agents invoke python-style-checker

[When the agent asks for context]
Review all Python files in my calculator project and provide a style report.
```

The agent runs autonomously and provides a comprehensive report!

#### Modifying Agents

To update an agent:

```
/agents edit python-style-checker
```

To delete:

```
/agents delete python-style-checker
```

### 8.4 Subagent Design Patterns

Let's explore effective patterns for agent design.

#### Read-Only Research Agents

**Purpose**: Gather information without modifying anything

**Tools**: Read, Glob, Grep, WebSearch

**Example**:
```
Name: dependency-analyzer
Description: Analyzes project dependencies and checks for updates
Tools: Read, Glob, Grep, WebSearch
```

#### Code Review Agents

**Purpose**: Analyze code quality

**Tools**: Read, Glob, Grep

**Example**:
```
Name: security-auditor
Description: Checks code for common security vulnerabilities
Tools: Read, Glob, Grep
```

#### Automated Testing Agents

**Purpose**: Run tests and analyze results

**Tools**: Read, Bash, Write (for test reports)

**Example**:
```
Name: test-runner
Description: Runs test suites and generates coverage reports
Tools: Read, Bash, Write
```

#### Documentation Agents

**Purpose**: Generate or update documentation

**Tools**: Read, Write, Edit, Glob

**Example**:
```
Name: doc-generator
Description: Creates docstrings and README files
Tools: Read, Write, Edit, Glob
```

#### Background vs Foreground Execution

Some agents can run in the background:

```
/agents invoke my-agent --background
```

This lets you continue working while the agent runs. You'll be notified when it completes.

### 8.5 Chapter 8 Exercise: Custom Code Review Agent

Build a specialized agent for your learning projects!

#### Objective

Create a custom agent that reviews Python code specifically for beginner-friendly improvements.

#### The Challenge

```
Help me create a custom subagent called "beginner-code-coach" that:

1. Reviews Python code with beginners in mind
2. Checks for:
   - Appropriate use of comments (not too many, not too few)
   - Function complexity (are functions trying to do too much?)
   - Variable naming clarity
   - Proper use of Python features (lists, loops, functions)
   - Opportunities to simplify code

3. Provides educational explanations, not just criticism
4. Suggests learning resources for concepts the code could improve on

Create this agent, then test it on my calculator.py file.
```

#### Testing

After creation:

1. Run the agent on one of your practice files
2. Read its report
3. Make improvements based on feedback
4. Run it again - does it recognize the improvements?

#### Reflection

Think about:
- What other custom agents would be useful for your learning?
- How could agents help automate repetitive tasks?
- What's the balance between agent autonomy and your control?

### 8.6 Chapter 8 Checkpoint

You've entered the world of agents! Verify you:

- [ ] Understand the difference between interactive AI and autonomous agents
- [ ] Know about Claude Code's built-in subagents (Explore, Plan, general-purpose)
- [ ] Can create custom subagents with /agents
- [ ] Understand different agent design patterns
- [ ] Have created and tested at least one custom agent
- [ ] Can invoke, edit, and delete agents

**Amazing progress!** You're now working with autonomous AI. Next, we'll dive deeper into agent development concepts!

---

## Chapter 9: Agent Development Concepts

### 9.1 Agent Workflows

Understanding how agents work through complex tasks.

#### Sequential Tasks

Agents often work through steps in order:

```
1. Find all Python files
2. Read each file
3. Analyze for patterns
4. Generate report
5. Write report to file
```

Each step depends on the previous one completing.

#### Parallel Operations

Sometimes agents can do multiple things simultaneously:

```
Simultaneously:
- Search codebase for pattern A
- Search codebase for pattern B
- Search codebase for pattern C

Then combine results
```

Ask Claude:

```
Explain when agents should work sequentially vs in parallel. Give examples from programming tasks.
```

#### Error Handling

Good agents handle errors gracefully:

```
Try to read config file
├─ Success: Parse config and continue
└─ Failure: Use default config and warn user
```

When designing agents, consider:
- What could go wrong?
- How should the agent recover?
- Should it continue or stop?

#### Result Summarization

Agents working on large tasks should summarize:

```
Instead of: "Here's every single file I read and analyzed..." (thousands of lines)

Provide: "Analyzed 127 files. Found 23 issues:
- 12 style violations (files: a.py, b.py, ...)
- 8 potential bugs (files: c.py, d.py, ...)
- 3 performance concerns (files: e.py, ...)"
```

### 9.2 Permission Modes

Claude Code has different modes for how it asks permission to use tools.

#### Default Mode

**What happens**: Claude asks before each tool use

```
Claude wants to use the Read tool to read calculator.py
Allow? [y/n/always/never]
```

**When to use**: Learning, exploring, or working with important files

#### Accept Edits Mode

**What happens**: Claude can read freely but asks before modifications

**When to use**: Research tasks, code review, exploration

#### Don't Ask Mode

**What happens**: Claude uses tools freely without asking

**When to use**:
- Trusted automated workflows
- Long agent tasks where interruption is annoying
- When you trust Claude with your project

**Activate with**:
```bash
claude --no-permissions
```

#### Bypass Permissions

**What happens**: All tools allowed, no confirmations

**When to use**:
- Dedicated agent runs
- Sandboxed environments
- Automated scripts

**Warning**: Only use with trusted tasks!

#### Plan Mode

**What happens**: Claude can only read, not modify

**When to use**:
- Exploring unfamiliar codebases
- Planning changes before implementation
- Learning about complex systems

**Activate with**:
```bash
claude --plan-mode
```

Ask Claude:

```
Explain the tradeoffs between different permission modes. When should I use each?
```

### 9.3 Hooks Introduction

**Hooks** let you run code before or after Claude uses tools.

#### What Are Hooks?

Hooks are custom scripts that trigger on events:
- **PreToolUse**: Runs before Claude uses a tool
- **PostToolUse**: Runs after Claude uses a tool

Think of them like:
- PreToolUse = "Before you do that, let me check..."
- PostToolUse = "Now that you did that, let me record it..."

#### Common Use Cases

**Validation**:
```
PreToolUse on Write:
  Check if file path is in allowed directories
  Verify filename doesn't contain secrets
```

**Logging**:
```
PostToolUse on Edit:
  Log what file was changed
  Log what changes were made
  Timestamp the change
```

**Auditing**:
```
PostToolUse on Bash:
  Record all commands executed
  Log command outputs
  Track who/what ran commands
```

**Safety Checks**:
```
PreToolUse on Delete:
  Confirm file is not critical
  Create backup before deletion
```

#### Creating Hooks

Hooks are defined in your Claude Code settings file. Ask Claude:

```
Show me how to create a simple hook that logs every file read operation to a file called audit.log
```

Basic structure:

```json
{
  "hooks": {
    "postToolUse": [
      {
        "tool": "Read",
        "command": "echo 'Read file: $TOOL_PATH' >> audit.log"
      }
    ]
  }
}
```

#### Try This Now

Create a logging hook:

```
Help me create a hook that:
1. Triggers after any Edit operation
2. Logs to a file called changes.log
3. Includes timestamp, filename, and a note that a change was made
```

Test it by having Claude edit a file, then check the log!

### 9.4 Skills System

**Skills** are reusable templates for common tasks.

#### What Are Skills?

Skills are like macros - predefined workflows you can trigger with a command.

Difference from agents:
- **Agents**: Autonomous, make decisions, multi-step
- **Skills**: Predefined workflow, run the same way each time

Think of it like:
- Agent = "Figure out how to get to the destination"
- Skill = "Take this specific route every time"

#### Creating a Skill

Skills are defined in `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
```

Create a skill file, e.g., `.claude/skills/test.md`:

```markdown
---
name: test
description: Run tests and display results
---

Please run the test suite:

1. Execute: python3 -m pytest
2. If tests fail, show me the failure details
3. Summarize results: X passed, Y failed
```

#### Using Skills

Invoke with:

```
/test
```

Or in conversation:

```
Run the test skill
```

Claude follows the skill template!

#### When to Use Skills vs Agents

**Use skills for**:
- Repetitive tasks with same steps each time
- Quick workflows
- Project-specific shortcuts
- Common operations

**Use agents for**:
- Tasks requiring decision-making
- Exploration and research
- Adapting to different situations
- Complex multi-step processes

#### Example Skills

**Testing skill**:
```markdown
---
name: test
description: Run project tests
---
Run all tests and report results
```

**Commit skill**:
```markdown
---
name: commit
description: Stage and commit changes
---
1. Show git status
2. Stage appropriate files
3. Generate a descriptive commit message
4. Commit with that message
```

**Review skill**:
```markdown
---
name: review
description: Code review checklist
---
Review recent changes for:
- Code style
- Potential bugs
- Documentation
- Test coverage
```

### 9.5 Chapter 9 Exercise: Agent with Hooks

Build a complete agent-based workflow with logging!

#### Objective

Create a documentation agent that updates project docs, with hooks that log all changes.

#### The Challenge

```
Help me build this complete workflow:

1. Create hooks that log all file operations to a file called "doc-changes.log"

2. Create a custom agent called "doc-updater" that:
   - Reads all Python files
   - Finds functions missing docstrings
   - Adds appropriate docstrings
   - Updates the project README with function summaries

3. Create a skill called "document" that invokes this agent

4. Test the complete workflow and verify the hooks logged everything

Walk me through each step!
```

#### Testing

1. Run the skill: `/document`
2. Let the agent work
3. Check `doc-changes.log` - see all operations logged
4. Review the documentation changes
5. Run again - agent should find nothing to do

#### Reflection

This exercise combines:
- Custom agents
- Hooks for logging/auditing
- Skills for easy invocation
- Real workflow automation

Think about: What other workflows could you automate?

### 9.6 Chapter 9 Checkpoint

You now understand advanced agent concepts! Verify:

- [ ] Understand agent workflows (sequential, parallel, error handling)
- [ ] Know different permission modes and when to use each
- [ ] Understand hooks and can create basic hooks
- [ ] Know the difference between agents and skills
- [ ] Can create skills for repetitive tasks
- [ ] Have built an agent with hooks

**Outstanding!** You now have deep knowledge of Claude Code's agent system. Next: building real agents with code using the Agent SDK!

---

# Part 4: Building Real Agents

> **Goal**: Develop custom agents using the Claude Agent SDK

---

## Chapter 10: Agent SDK Introduction

### 10.1 Understanding the Agent SDK

Time to build agents programmatically!

#### SDK vs CLI

Ask Claude:

```
What's the difference between Claude Code CLI and the Claude Agent SDK? When should I use each?
```

**Claude Code CLI**:
- Interactive conversations
- Built-in agents and tools
- Great for manual work and learning

**Agent SDK**:
- Programmatic control
- Build custom automation
- Integrate Claude into your own tools
- Run agents from scripts

Think of it like:
- CLI = Talking to Claude directly
- SDK = Building programs that talk to Claude

#### When to Use the SDK

Use the SDK when you want to:
- Automate repetitive agent tasks
- Build custom tools that use Claude
- Integrate Claude into your applications
- Run agents on schedules (cron jobs, etc.)
- Build multi-agent systems

#### Python vs TypeScript

The SDK is available in both languages. We'll use Python since you're learning it!

TypeScript version exists for JavaScript/Node.js developers.

### 10.2 Your First SDK Agent (Python)

Let's build an agent with code!

#### Installation

First, install the SDK:

```bash
pip3 install claude-agent-sdk
```

Verify:

```bash
python3 -c "import claude_agent_sdk; print('SDK installed!')"
```

#### Setting Up API Key

The SDK needs your Anthropic API key (same one from CLI setup).

Verify it's set:

```bash
echo $ANTHROPIC_API_KEY
```

If empty, set it:

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

#### Your First Agent Script

Create a file called `my_first_agent.py`:

```python
import asyncio
from claude_agent_sdk import query

async def main():
    print("Starting agent...")

    async for message in query(
        prompt="List all Python files in the current directory and count how many there are."
    ):
        # Messages stream back as the agent works
        if hasattr(message, 'content'):
            print(message.content)

        if hasattr(message, 'result'):
            print("\nFinal result:")
            print(message.result)

# Run the async function
asyncio.run(main())
```

Run it:

```bash
python3 my_first_agent.py
```

The agent runs autonomously and reports results!

#### Understanding Async/Await

Python's `async`/`await` handles operations that take time (like waiting for API responses).

Key concepts:

```python
async def function():  # Defines an async function
    await something()  # Wait for this to finish

asyncio.run(main())  # Run async function
```

Ask Claude:

```
Explain Python's async/await in simple terms. Why does the Agent SDK use it?
```

(Short answer: API calls take time; async lets your program do other things while waiting)

### 10.3 Agent SDK Fundamentals

Let's explore the SDK's core features.

#### The query Function

The basic building block:

```python
from claude_agent_sdk import query

async for message in query(
    prompt="Your task here",
    options=ClaudeAgentOptions(...)
):
    # Handle messages
```

#### ClaudeAgentOptions

Configure how the agent behaves:

```python
from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(
    allowed_tools=["Read", "Glob", "Grep"],  # Only these tools
    working_directory="/path/to/project",     # Where to operate
    model="claude-sonnet-4-5",                # Which model
)

async for message in query(prompt="...", options=options):
    # ...
```

#### Message Types

The agent sends different types of messages:

```python
async for message in query(prompt="..."):
    if hasattr(message, 'content'):
        # Text content - agent is "thinking out loud"
        print(f"Agent: {message.content}")

    if hasattr(message, 'tool_use'):
        # Agent is using a tool
        print(f"Using tool: {message.tool_use.name}")

    if hasattr(message, 'result'):
        # Final result
        print(f"Done: {message.result}")
```

#### Error Handling

Always handle potential errors:

```python
try:
    async for message in query(prompt="..."):
        # Process messages
        pass
except Exception as e:
    print(f"Error: {e}")
```

### 10.4 Tool Configuration

Control what the agent can do.

#### Allowed Tools

Specify exactly which tools the agent can use:

```python
options = ClaudeAgentOptions(
    allowed_tools=["Read", "Glob", "Grep"]  # Read-only
)
```

This creates a safe, read-only agent!

#### Disallowed Tools

Alternatively, block specific tools:

```python
options = ClaudeAgentOptions(
    disallowed_tools=["Bash", "Write"]  # Can't run commands or create files
)
```

#### Tool Restrictions

Some tools can have specific restrictions:

```python
options = ClaudeAgentOptions(
    allowed_tools=["Read", "Write"],
    tool_config={
        "Write": {
            "allowed_paths": ["/path/to/safe/directory"]
        }
    }
)
```

#### Building Read-Only Agents

For safe exploration:

```python
def create_safe_agent():
    return ClaudeAgentOptions(
        allowed_tools=["Read", "Glob", "Grep", "WebSearch"],
        # No Write, Edit, or Bash
    )

async for message in query(
    prompt="Analyze this codebase for security issues",
    options=create_safe_agent()
):
    # Agent can explore but not modify
    pass
```

### 10.5 Chapter 10 Exercise: File Organization Agent

Build a practical agent using the SDK!

#### Objective

Create a Python script that uses the Agent SDK to organize files by type.

#### The Challenge

Ask Claude:

```
Help me create a Python script using the Claude Agent SDK that:

1. Takes a directory path as a command-line argument
2. Creates an agent that:
   - Scans the directory
   - Groups files by extension (*.py, *.txt, *.md, etc.)
   - Creates subdirectories for each type
   - Suggests an organization plan (but doesn't execute it yet - we'll add that later)
3. Prints a summary of what it found

Include:
- Proper async/await usage
- Error handling
- Command-line argument parsing
- Comments explaining each part
```

#### Building Incrementally

Start with:

1. **Basic structure**: Script that runs an agent
2. **File scanning**: Agent that lists files
3. **Categorization**: Group by type
4. **Report generation**: Print summary

#### Sample Output

```bash
python3 organize_files.py ~/Downloads

Scanning directory...

Found files:
- Python files (*.py): 15
- Text files (*.txt): 8
- Markdown files (*.md): 3
- Images (*.png, *.jpg): 42
- Others: 7

Suggested organization:
- Create "python/" directory, move 15 files
- Create "documents/" directory, move 11 files
- Create "images/" directory, move 42 files
- Create "misc/" directory, move 7 files
```

#### Testing

Test on a directory with various file types. Does the agent correctly categorize everything?

### 10.6 Chapter 10 Checkpoint

You've started building agents programmatically! Verify:

- [ ] Installed claude-agent-sdk
- [ ] Understand SDK vs CLI differences
- [ ] Can write basic async/await Python code
- [ ] Understand the query function and ClaudeAgentOptions
- [ ] Can configure tool permissions
- [ ] Have built and run an agent script

**Fantastic!** You're now building agents with code. Next: advanced SDK features!

---

## Chapter 11: Advanced Agent Development

### 11.1 Sessions in the SDK

Sessions let agents maintain context across multiple interactions.

#### Why Sessions Matter

Without sessions, each agent run is independent:

```python
# First run - agent learns about project
async for message in query(prompt="Analyze my Python project"):
    pass

# Second run - agent has no memory of first run!
async for message in query(prompt="Based on your analysis, suggest improvements"):
    pass  # Agent doesn't remember the analysis!
```

With sessions, context is maintained.

#### Creating Sessions

```python
from claude_agent_sdk import start_session, query_session

# Start a new session
session_id = await start_session()

# Use the session
async for message in query_session(
    session_id=session_id,
    prompt="Analyze my Python project"
):
    pass

# Later, continue the same session
async for message in query_session(
    session_id=session_id,
    prompt="Based on your analysis, suggest improvements"
):
    # Agent remembers the previous analysis!
    pass
```

#### Session IDs

Each session has a unique ID. You can:
- Store session IDs for later use
- Resume sessions across different script runs
- Manage multiple concurrent sessions

```python
# Save session ID
session_id = await start_session()
with open("session_id.txt", "w") as f:
    f.write(session_id)

# Later, load and resume
with open("session_id.txt", "r") as f:
    session_id = f.read().strip()

async for message in query_session(session_id=session_id, prompt="Continue..."):
    pass
```

#### Forking Workflows

Create branches from a session:

```python
# Base session - analyze project
base_session = await start_session()
async for message in query_session(base_session, prompt="Analyze project"):
    pass

# Fork 1 - try approach A
fork_a = await fork_session(base_session)
async for message in query_session(fork_a, prompt="Try refactoring approach A"):
    pass

# Fork 2 - try approach B
fork_b = await fork_session(base_session)
async for message in query_session(fork_b, prompt="Try refactoring approach B"):
    pass

# Compare results from both forks!
```

### 11.2 Hooks in Code

Implement hooks programmatically for advanced control.

#### Callback Functions

Hooks in SDK are callback functions:

```python
from claude_agent_sdk import query, ClaudeAgentOptions

def before_tool_use(tool_name, tool_params):
    """Called before any tool is used"""
    print(f"About to use {tool_name} with params: {tool_params}")

    # Return False to block the tool use
    if tool_name == "Bash" and "rm -rf" in str(tool_params):
        print("BLOCKED: Dangerous command!")
        return False

    return True  # Allow the tool use

def after_tool_use(tool_name, tool_params, result):
    """Called after tool completes"""
    print(f"Completed {tool_name}, result: {result}")

    # Log to file
    with open("tool_usage.log", "a") as f:
        f.write(f"{tool_name}: {tool_params}\n")

options = ClaudeAgentOptions(
    before_tool_use=before_tool_use,
    after_tool_use=after_tool_use
)

async for message in query(prompt="...", options=options):
    pass
```

#### Hook Matchers

Apply hooks only to specific tools:

```python
def create_write_validator():
    """Only allows writes to specific directories"""
    def validate(tool_name, params):
        if tool_name == "Write":
            path = params.get("file_path", "")
            allowed = ["/safe/directory", "/another/safe/path"]

            if not any(path.startswith(p) for p in allowed):
                print(f"BLOCKED: Write to {path} not allowed")
                return False

        return True

    return validate

options = ClaudeAgentOptions(
    before_tool_use=create_write_validator()
)
```

#### Practical Hook Examples

**Audit logging**:

```python
import json
from datetime import datetime

def audit_logger(tool_name, params, result):
    entry = {
        "timestamp": datetime.now().isoformat(),
        "tool": tool_name,
        "params": params,
        "result": str(result)[:100]  # Truncate for readability
    }

    with open("audit.jsonl", "a") as f:
        f.write(json.dumps(entry) + "\n")
```

**Rate limiting**:

```python
from time import time

class RateLimiter:
    def __init__(self, max_per_minute=10):
        self.max_per_minute = max_per_minute
        self.calls = []

    def check(self, tool_name, params):
        now = time()
        # Remove calls older than 1 minute
        self.calls = [t for t in self.calls if now - t < 60]

        if len(self.calls) >= self.max_per_minute:
            print("RATE LIMIT: Too many tool calls")
            return False

        self.calls.append(now)
        return True

limiter = RateLimiter()
options = ClaudeAgentOptions(before_tool_use=limiter.check)
```

### 11.3 MCP Integration in SDK

Connect MCP servers programmatically.

#### Configuring MCP Servers

```python
from claude_agent_sdk import query, ClaudeAgentOptions, MCPConfig

mcp_config = MCPConfig(
    servers=[
        {
            "name": "github",
            "command": "npx",
            "args": ["-y", "@anthropics/mcp-server-github"],
            "env": {
                "GITHUB_TOKEN": "your-token-here"
            }
        }
    ]
)

options = ClaudeAgentOptions(
    mcp_config=mcp_config
)

async for message in query(
    prompt="List my GitHub repositories",
    options=options
):
    pass
```

#### Multiple MCP Servers

```python
mcp_config = MCPConfig(
    servers=[
        {
            "name": "github",
            "command": "npx",
            "args": ["-y", "@anthropics/mcp-server-github"],
            "env": {"GITHUB_TOKEN": "..."}
        },
        {
            "name": "filesystem",
            "command": "npx",
            "args": ["-y", "@anthropics/mcp-server-filesystem"]
        }
    ]
)
```

#### Managing MCP Server Connections

```python
# Check which servers are connected
async def list_mcp_tools(options):
    async for message in query(
        prompt="What MCP tools do you have access to?",
        options=options
    ):
        if hasattr(message, 'result'):
            print(message.result)
```

### 11.4 Subagents in SDK

Build multi-agent systems programmatically!

#### Defining Custom Agents in Code

```python
from claude_agent_sdk import define_agent, query, ClaudeAgentOptions

# Define a specialized agent
code_reviewer = define_agent(
    name="code-reviewer",
    description="Reviews Python code for style and quality",
    instructions="""
    When invoked, analyze Python files for:
    - PEP 8 style compliance
    - Code clarity and readability
    - Potential bugs
    - Performance issues

    Provide specific line numbers and detailed explanations.
    """,
    allowed_tools=["Read", "Glob", "Grep"]
)

# Use the agent
async for message in query(
    prompt="Review all Python files in the project",
    options=ClaudeAgentOptions(agent=code_reviewer)
):
    pass
```

#### Agent Delegation

Create agents that delegate to other agents:

```python
# Define specialized agents
style_checker = define_agent(
    name="style-checker",
    description="Checks code style",
    instructions="Focus only on PEP 8 style compliance",
    allowed_tools=["Read", "Glob", "Grep"]
)

bug_finder = define_agent(
    name="bug-finder",
    description="Finds potential bugs",
    instructions="Look for logic errors and edge cases",
    allowed_tools=["Read", "Glob", "Grep"]
)

# Main agent that coordinates
async def comprehensive_review():
    print("Running style check...")
    async for message in query(
        prompt="Check code style",
        options=ClaudeAgentOptions(agent=style_checker)
    ):
        if hasattr(message, 'result'):
            style_results = message.result

    print("Running bug check...")
    async for message in query(
        prompt="Find potential bugs",
        options=ClaudeAgentOptions(agent=bug_finder)
    ):
        if hasattr(message, 'result'):
            bug_results = message.result

    # Combine and report
    print("=== Comprehensive Review ===")
    print("Style Issues:", style_results)
    print("Potential Bugs:", bug_results)

asyncio.run(comprehensive_review())
```

#### Multi-Agent Workflows

Build complex workflows:

```python
async def multi_agent_workflow():
    # Agent 1: Research
    research_agent = define_agent(
        name="researcher",
        description="Researches best practices",
        instructions="Search for current best practices",
        allowed_tools=["Read", "WebSearch"]
    )

    async for message in query(
        prompt="Research Python testing best practices",
        options=ClaudeAgentOptions(agent=research_agent)
    ):
        if hasattr(message, 'result'):
            best_practices = message.result

    # Agent 2: Implementation
    implementer = define_agent(
        name="implementer",
        description="Implements code based on requirements",
        instructions=f"Using these best practices: {best_practices}",
        allowed_tools=["Read", "Write", "Edit"]
    )

    async for message in query(
        prompt="Add tests to functions missing them",
        options=ClaudeAgentOptions(agent=implementer)
    ):
        pass

    # Agent 3: Reviewer
    reviewer = define_agent(
        name="reviewer",
        description="Reviews implementation quality",
        allowed_tools=["Read", "Bash"]
    )

    async for message in query(
        prompt="Review the new tests and run them",
        options=ClaudeAgentOptions(agent=reviewer)
    ):
        pass

asyncio.run(multi_agent_workflow())
```

### 11.5 Chapter 11 Exercise: Multi-Agent Research System

Build a sophisticated multi-agent system!

#### Objective

Create a research system with specialized agents that work together.

#### The Challenge

```
Help me build a multi-agent research system with these agents:

1. **Finder Agent**: Finds all Python files that match criteria
   - Tools: Glob, Grep
   - Returns list of relevant files

2. **Analyzer Agent**: Deep analysis of specific files
   - Tools: Read, WebSearch
   - Analyzes complexity, patterns, issues

3. **Reporter Agent**: Generates formatted reports
   - Tools: Read, Write
   - Creates markdown reports with findings

Create a main script that:
- Asks user what to research (e.g., "error handling patterns")
- Finder locates relevant files
- Analyzer examines each file
- Reporter compiles everything into a report

Include error handling, progress updates, and session management.
```

#### Building Process

1. Define each agent with specific responsibilities
2. Build the coordination logic
3. Test with different research queries
4. Add session management to maintain context
5. Add hooks for logging

#### Sample Usage

```bash
python3 research_system.py "error handling patterns"

[Finder] Searching for files with error handling...
Found 8 relevant files

[Analyzer] Analyzing calculator.py...
[Analyzer] Analyzing file_processor.py...
...

[Reporter] Generating report...
Report saved to: error_handling_research.md
```

### 11.6 Chapter 11 Checkpoint

You've mastered advanced agent development! Verify:

- [ ] Understand sessions and can maintain context
- [ ] Can implement hooks in code for validation/logging
- [ ] Know how to connect MCP servers programmatically
- [ ] Can define custom agents in code
- [ ] Understand multi-agent workflows and delegation
- [ ] Have built a multi-agent system

**Incredible work!** You're now building sophisticated AI systems. Next: real-world agent projects!

---

## Chapter 12: Real-World Agent Projects

Time to build complete, practical agents!

### 12.1 Project 1: Code Documentation Agent

Build an agent that maintains project documentation.

#### Objectives

Create an agent that:
- Scans Python files for functions without docstrings
- Generates appropriate docstrings
- Updates or creates README files
- Maintains a changelog

#### Implementation Guide

Ask Claude:

```
Help me build a complete documentation agent with these features:

1. **Docstring Generator**
   - Find functions without docstrings
   - Analyze function code to understand purpose
   - Generate comprehensive docstrings (Google style)
   - Add docstrings to files

2. **README Maintainer**
   - List all modules and their purposes
   - Document main entry points
   - Include usage examples
   - Keep installation instructions updated

3. **Changelog Tracker**
   - Track what files changed
   - Categorize changes (added, modified, fixed)
   - Update CHANGELOG.md

4. **Usage**
   - Run as: python3 doc_agent.py
   - Includes dry-run mode (shows what would change)
   - Includes --apply mode (actually makes changes)

Build it step by step with proper error handling and logging.
```

#### Features to Implement

**Phase 1: Analysis**
- Scan project structure
- Find undocumented code
- Identify outdated documentation

**Phase 2: Generation**
- Create docstrings
- Write/update README
- Update changelog

**Phase 3: Review**
- Show diff of proposed changes
- Ask for confirmation
- Apply changes

#### Testing

Test on your calculator project:

```bash
python3 doc_agent.py --dry-run
# Review proposed changes

python3 doc_agent.py --apply
# Apply changes

# Verify: cat calculator.py
# Should have comprehensive docstrings!
```

### 12.2 Project 2: Testing Assistant Agent

Build an agent that improves test coverage.

#### Objectives

- Analyze code to find untested functions
- Generate appropriate test cases
- Run tests and report results
- Suggest additional edge cases

#### Implementation Guide

```
Help me build a testing assistant agent:

1. **Coverage Analyzer**
   - Find all functions in the codebase
   - Identify which have tests
   - Calculate coverage percentage
   - Prioritize which functions need tests most

2. **Test Generator**
   - Generate pytest test cases
   - Include normal cases
   - Include edge cases
   - Include error cases

3. **Test Runner**
   - Run pytest
   - Parse results
   - Show detailed failure information
   - Suggest fixes for failing tests

4. **Continuous Improvement**
   - After tests pass, suggest more edge cases
   - Recommend property-based testing where appropriate
   - Identify integration test opportunities

Build with proper async/await and progress reporting.
```

#### Example Test Generation

For this function:

```python
def divide(a, b):
    return a / b
```

Agent generates:

```python
import pytest

def test_divide_normal_case():
    assert divide(10, 2) == 5
    assert divide(15, 3) == 5

def test_divide_zero():
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_divide_negative():
    assert divide(-10, 2) == -5
    assert divide(10, -2) == -5

def test_divide_floats():
    assert divide(10, 3) == pytest.approx(3.333, rel=1e-3)
```

#### Testing

```bash
python3 test_agent.py analyze
# Shows coverage report

python3 test_agent.py generate
# Creates test files

python3 test_agent.py run
# Runs all tests

python3 test_agent.py improve
# Suggests additional tests
```

### 12.3 Project 3: GitHub Workflow Agent

Build an agent that automates GitHub workflows.

#### Objectives

- Monitor GitHub issues
- Create branches for features
- Implement simple features autonomously
- Create pull requests

#### Prerequisites

- GitHub MCP server installed and configured
- Repository with issues

#### Implementation Guide

```
Help me build a GitHub workflow automation agent:

1. **Issue Monitor**
   - List open issues
   - Filter for "good first issue" or "bug" labels
   - Prioritize by labels and age

2. **Branch Creator**
   - For selected issue, create branch
   - Branch name: issue-{number}-{short-description}
   - Switch to new branch

3. **Implementation Agent**
   - Read issue description
   - Understand requirements
   - Make necessary code changes
   - Run tests to verify
   - Commit changes with descriptive message

4. **PR Creator**
   - Create pull request
   - Reference issue in description
   - Add summary of changes
   - Request review

Build with safety checks and dry-run mode!
```

#### Safety Features

**Important**: This agent modifies code and interacts with GitHub!

Include:
- Dry-run mode (show what would happen)
- Manual approval steps
- Test verification before committing
- Clear logging of all actions

#### Example Workflow

```bash
python3 github_agent.py --monitor
# Lists issues

python3 github_agent.py --work-on-issue 42 --dry-run
# Shows implementation plan

python3 github_agent.py --work-on-issue 42 --apply
# Actually implements and creates PR
```

#### Testing

Create a test repository with:
1. A simple Python project
2. A few issues with clear requirements
3. Existing tests

Run the agent and see it:
1. Pick an issue
2. Create a branch
3. Implement the feature
4. Create a PR

### 12.4 Best Practices Summary

Key principles from these projects:

#### Design Principles

**1. Single Responsibility**
Each agent has one clear purpose. Don't make do-everything agents.

**2. Defensive Programming**
- Validate inputs
- Handle errors gracefully
- Log everything
- Include dry-run modes

**3. User Control**
- Show what will happen before doing it
- Provide confirmation steps
- Allow undo/rollback

**4. Composability**
Build small agents that work together, not monolithic ones.

#### Error Handling Strategies

```python
async def robust_agent():
    try:
        async for message in query(prompt="..."):
            try:
                # Process message
                pass
            except Exception as e:
                print(f"Error processing message: {e}")
                # Continue with next message
    except KeyboardInterrupt:
        print("Agent interrupted by user")
    except Exception as e:
        print(f"Fatal error: {e}")
        # Log error
        # Cleanup
    finally:
        # Always cleanup
        print("Agent finished")
```

#### Performance Considerations

**Minimize API calls**:
- Batch operations when possible
- Use sessions to maintain context
- Cache results when appropriate

**Efficient prompting**:
- Be specific to get better results faster
- Provide relevant context upfront
- Use structured output formats

**Parallel operations**:
```python
import asyncio

async def parallel_analysis():
    # Run multiple agents concurrently
    tasks = [
        analyze_file("file1.py"),
        analyze_file("file2.py"),
        analyze_file("file3.py"),
    ]

    results = await asyncio.gather(*tasks)
    return results
```

#### Security Considerations

**1. Validate file paths**:
```python
import os

def is_safe_path(path, base_dir):
    abs_path = os.path.abspath(path)
    abs_base = os.path.abspath(base_dir)
    return abs_path.startswith(abs_base)
```

**2. Sanitize inputs**:
```python
def sanitize_command(cmd):
    dangerous = ["rm -rf", "sudo", "chmod 777"]
    for pattern in dangerous:
        if pattern in cmd:
            raise ValueError(f"Dangerous command detected: {pattern}")
    return cmd
```

**3. Use read-only when possible**:
```python
readonly_options = ClaudeAgentOptions(
    allowed_tools=["Read", "Glob", "Grep"]
)
```

**4. Never commit secrets**:
```python
def check_for_secrets(content):
    patterns = [
        r'api[_-]?key',
        r'password',
        r'secret',
        r'token',
    ]
    # Check content against patterns
    # Warn if found
```

### 12.5 Chapter 12 Exercise: Build Your Own Agent

Now build an agent for a problem you care about!

#### Choose Your Project

Ideas:
- **Code quality enforcer**: Maintains style and quality standards
- **Dependency updater**: Keeps requirements.txt current
- **Performance profiler**: Finds and suggests performance improvements
- **Security auditor**: Checks for common vulnerabilities
- **Learning assistant**: Analyzes your code and suggests learning resources

Or something completely different!

#### Requirements

Your agent should:
1. Solve a real problem
2. Use multiple tools effectively
3. Handle errors gracefully
4. Log its actions
5. Have both dry-run and apply modes
6. Include comprehensive documentation

#### Building Process

1. **Design**: Write out what the agent should do
2. **Plan**: Break into smaller components
3. **Build**: Implement incrementally
4. **Test**: Thoroughly test edge cases
5. **Document**: Write README and usage examples
6. **Share**: Consider open-sourcing it!

#### Get Claude's Help

```
I want to build an agent that [YOUR IDEA].

Help me:
1. Refine the idea and scope it appropriately
2. Design the architecture
3. Identify potential challenges
4. Build it step by step
5. Test thoroughly

Let's start with discussing the design!
```

### 12.6 Chapter 12 Checkpoint

You've built real, practical agents! Verify:

- [ ] Built a documentation agent
- [ ] Built a testing assistant agent
- [ ] Built a GitHub workflow agent
- [ ] Understand agent design principles
- [ ] Know error handling strategies
- [ ] Understand security considerations
- [ ] Have built your own custom agent

**Phenomenal achievement!** You're now building production-quality AI agents. Let's explore Claude Code's internals and what's next!

---

# Part 5: Mastery & Next Steps

> **Goal**: Deep understanding and continued learning

---

## Chapter 13: Understanding Claude Code Internals

### 13.1 How Claude Code Works

Let's peek under the hood!

#### Architecture Overview

Ask Claude:

```
Explain how Claude Code works internally. What happens from when I type a message to when I get a response?
```

High-level flow:

1. **User Input**: You type a message
2. **Context Assembly**: Claude Code gathers relevant context (conversation history, files, etc.)
3. **API Call**: Sends to Anthropic's API with context
4. **Model Processing**: Claude (the AI model) processes the request
5. **Tool Decisions**: Claude decides which tools to use
6. **Tool Execution**: Claude Code executes tools locally
7. **Result Processing**: Results are added to context
8. **Response Generation**: Claude generates final response
9. **Display**: Response shown to you

#### Tool Execution Flow

When Claude uses a tool:

```
Claude: "I need to read calculator.py"
    ↓
Claude Code: Checks permissions
    ↓
User: Approves
    ↓
Claude Code: Reads file from disk
    ↓
Claude Code: Sends file content back to Claude
    ↓
Claude: Analyzes content, responds
```

#### Context Management

Claude Code manages context by:
- Keeping conversation history
- Tracking file contents that were read
- Maintaining session state
- Compacting when needed

### 13.2 Configuration System

Claude Code is highly configurable!

#### Settings File Location

Settings are in: `~/.claude/settings.json`

View current settings:

```bash
cat ~/.claude/settings.json
```

#### Common Settings

```json
{
  "model": "claude-sonnet-4-5",
  "default_permissions": "ask",
  "max_context_tokens": 200000,
  "agents": {
    "explore": { "enabled": true },
    "plan": { "enabled": true }
  },
  "hooks": {},
  "mcp_servers": {}
}
```

#### Customizing Behavior

Ask Claude:

```
Help me customize my Claude Code settings:

1. Set default permission mode to "accept-edits"
2. Enable automatic context compaction at 150k tokens
3. Add a custom agent for code review
4. Configure GitHub MCP server at user scope

Show me the updated settings file.
```

#### Environment Variables

Key environment variables:

```bash
export ANTHROPIC_API_KEY="your-key"
export CLAUDE_CODE_DIR="~/.claude"  # Custom config location
export CLAUDE_MODEL="claude-sonnet-4-5"  # Default model
```

### 13.3 Plugin System

Claude Code supports plugins for extending functionality.

#### What Are Plugins?

Plugins add new capabilities:
- Custom tools
- New commands
- UI modifications
- Integration with other services

#### Finding Plugins

```
Can you search for available Claude Code plugins and show me interesting ones?
```

#### Installing Plugins

(Plugin system details depend on Claude Code version)

```bash
claude plugin install <plugin-name>
```

### 13.4 Advanced Features

#### Custom Tool Development

You can create your own tools! Ask Claude:

```
How do I create a custom tool for Claude Code? Walk me through building a simple example.
```

Basic structure:

```python
from claude_code.tools import Tool

class MyCustomTool(Tool):
    name = "my_tool"
    description = "Does something cool"

    def execute(self, **kwargs):
        # Tool logic here
        return result
```

#### Prompt Templates

Create reusable prompts:

```markdown
# .claude/templates/code-review.md
Please review this code for:
- Style and readability
- Potential bugs
- Performance issues
- Security concerns

Provide specific line numbers and detailed explanations.
```

Use with:

```
/template code-review
```

#### Workspace Management

Claude Code supports project-specific configurations:

```
project/
  .claude/
    config.json       # Project-specific settings
    agents/           # Custom agents for this project
    skills/           # Project skills
    CLAUDE.md         # Project context
```

### 13.5 Performance Optimization

Make Claude Code work faster and more efficiently!

#### Efficient Prompting

**Bad** (vague, requires back-and-forth):
```
Make my code better
```

**Good** (specific, actionable):
```
Refactor the calculate_average() function in stats.py to:
1. Handle empty lists (return 0)
2. Use a more efficient algorithm
3. Add type hints
4. Include a docstring
```

#### Context Window Management

**Strategies**:

1. **Start fresh** for unrelated topics
2. **Use /compact** for long sessions
3. **Reference files by name** instead of "that file we looked at earlier"
4. **Don't paste huge files** - ask Claude to read them instead

#### Caching Strategies

Claude caches API responses. Take advantage:

- **Consistent file paths**: Cached file content reused
- **Session continuity**: Resume sessions to use cached context
- **Stable prompts**: Similar prompts benefit from caching

#### Cost Considerations

API usage costs money! Optimize:

**Minimize token usage**:
- Be concise in prompts
- Use /compact regularly
- Don't include unnecessary context

**Choose appropriate models**:
- Haiku: Fast, cheap, good for simple tasks
- Sonnet: Balanced (default)
- Opus: Most capable, more expensive

**Batch operations**:
Instead of:
```
Review file1.py
[wait for response]
Review file2.py
[wait for response]
```

Do:
```
Review these files: file1.py, file2.py, file3.py
Provide a summary for each.
```

### 13.6 Chapter 13 Checkpoint

You understand Claude Code deeply! Verify:

- [ ] Understand the architecture and tool execution flow
- [ ] Know where settings are and can customize them
- [ ] Understand environment variables
- [ ] Know about the plugin system
- [ ] Can optimize for performance and cost
- [ ] Understand context management strategies

**Masterful!** You now know Claude Code inside and out. Final chapter: staying current and contributing!

---

## Chapter 14: Community and Continued Learning

### 14.1 Official Resources

#### Documentation

- **Claude Code Docs**: https://code.claude.com/docs
  - Comprehensive guides
  - API reference
  - Tutorials

- **Agent SDK Docs**: https://platform.claude.com/docs/agent-sdk
  - SDK reference
  - Code examples
  - Best practices

- **MCP Documentation**: https://modelcontextprotocol.io
  - Protocol specifications
  - Server development guides
  - Integration examples

#### Release Notes

Stay updated:
- Follow Claude Code releases on GitHub
- Read release notes for new features
- Update regularly: `brew upgrade claude-code`

#### Community

- **GitHub Discussions**: Ask questions, share projects
- **Discord/Slack**: Real-time community help
- **Twitter/X**: Follow @AnthropicAI for announcements

### 14.2 Learning Resources

#### Tutorials

Ask Claude:

```
Find recent tutorials and blog posts about Claude Code and the Agent SDK. What are people building?
```

#### Example Repositories

Browse GitHub for:
- `awesome-claude-code`: Curated list of resources
- Example agent projects
- MCP server implementations
- Plugin repositories

#### Video Content

Search for:
- YouTube tutorials
- Conference talks
- Coding livestreams

#### Blogs and Articles

- Anthropic's blog
- Developer blogs
- Medium articles
- Dev.to posts

### 14.3 Contributing to the Ecosystem

Give back to the community!

#### Building MCP Servers

MCP servers are a great way to contribute. Ideas:
- Integration with your favorite service
- Tools for your industry
- Educational servers for learners

Ask Claude:

```
I want to build an MCP server for [SERVICE]. Help me:
1. Design the server's capabilities
2. Plan the implementation
3. Set up the development environment
4. Build and test it
5. Publish it to the registry
```

#### Creating Plugins

Build Claude Code plugins:
- New tools
- UI enhancements
- Workflow automation

#### Sharing Agents and Skills

Open-source your custom agents!

```bash
# In your project
mkdir shared_agents
cp .claude/agents/my-awesome-agent.json shared_agents/
# Push to GitHub
```

Others can use:

```bash
claude agent import https://github.com/you/repo/shared_agents/my-awesome-agent.json
```

#### Documentation Improvements

Found something unclear? Contribute:
- Fix typos
- Add examples
- Write tutorials
- Translate docs

### 14.4 Building a Portfolio

Showcase your AI agent work!

#### Portfolio Projects

Build impressive projects:
- **Automation tools**: Real productivity boosters
- **Code analysis tools**: Help other developers
- **Integration projects**: Connect services creatively
- **Educational tools**: Help others learn

#### Documenting Your Work

For each project:

1. **README**: What it does, how to use it
2. **Demo video**: Show it in action
3. **Blog post**: Explain how you built it
4. **GitHub repo**: Clean, well-organized code

#### Sharing Your Knowledge

- Write tutorials
- Give talks at meetups
- Create video content
- Mentor others

### 14.5 Staying Updated

Technology moves fast. Stay current:

#### Follow Key Sources

- Anthropic's announcements
- Claude Code changelog
- MCP registry updates
- Community highlights

#### Experiment with New Features

When new features launch:
- Read the documentation
- Try them immediately
- Build something with them
- Share your experience

#### Join Beta Programs

- Early access to features
- Provide feedback
- Influence direction

### 14.6 Advanced Topics to Explore

Where to go from here:

#### 1. Multi-Agent Orchestration

Build systems where multiple agents collaborate on complex tasks.

#### 2. Custom Model Fine-Tuning

Explore fine-tuning Claude for specialized domains.

#### 3. Production Deployment

Learn to:
- Deploy agents as services
- Monitor performance
- Handle scale
- Manage costs

#### 4. Integration Architectures

Build agents that integrate with:
- CI/CD pipelines
- Monitoring systems
- Databases
- APIs

#### 5. AI Safety and Ethics

Study:
- Responsible AI use
- Bias mitigation
- Privacy considerations
- Security best practices

### 14.7 Your Learning Journey Ahead

You've come incredibly far! From not knowing what a terminal was to building autonomous AI agents.

#### Next Steps

1. **Build consistently**: Regular practice matters more than intensity
2. **Solve real problems**: Use agents for genuine needs
3. **Share your work**: Help others and get feedback
4. **Keep learning**: Technology evolves rapidly
5. **Teach others**: Teaching deepens understanding

#### Setting Goals

Consider goals like:
- Build 10 different agents
- Contribute to 3 open-source projects
- Write 5 blog posts about your learnings
- Create a YouTube series on agent development
- Build a portfolio project you're proud of

#### Remember

- **Every expert was once a beginner**
- **Mistakes are how you learn**
- **The community is here to help**
- **Your unique perspective is valuable**
- **Keep building, keep learning**

### 14.8 Final Checkpoint

You've completed the guide! Reflect on what you've learned:

- [ ] Mac terminal proficiency
- [ ] Python programming skills
- [ ] Claude Code mastery
- [ ] Understanding of LLMs
- [ ] MCP integrations
- [ ] Custom agent development
- [ ] Agent SDK programming
- [ ] Multi-agent systems
- [ ] Real-world projects
- [ ] Community participation

**Congratulations!** You're now a capable Python programmer and AI agent developer. The skills you've gained are in high demand and will continue to be valuable as AI technology evolves.

---

# Reference

## Glossary of Terms

**Agent**: An autonomous AI that can use tools and complete multi-step tasks independently

**API (Application Programming Interface)**: A way for programs to talk to each other

**Async/Await**: Python syntax for handling operations that take time (like network requests)

**Bash**: The terminal/shell program on Mac (command-line interface)

**CLI (Command-Line Interface)**: Text-based way to interact with programs (opposite of GUI)

**Commit**: In git, a saved snapshot of your code at a point in time

**Context Window**: The amount of text an LLM can "see" at once

**Docstring**: Documentation inside Python code explaining what functions do

**Git**: Version control system that tracks changes to code over time

**GitHub**: Website for hosting git repositories and collaborating on code

**Glob**: Pattern matching for finding files (e.g., `*.py` finds all Python files)

**Hook**: Custom code that runs before or after specific events

**IDE (Integrated Development Environment)**: Software for writing code (like VS Code)

**Inference**: When an AI model generates responses (using its training)

**LLM (Large Language Model)**: AI trained on vast text to understand and generate language

**MCP (Model Context Protocol)**: System that lets Claude connect to external tools

**Package Manager**: Tool that installs software (Homebrew for Mac, pip for Python)

**Permission Mode**: How Claude asks for approval to use tools

**Pip**: Package manager for installing Python libraries

**Plugin**: Add-on that extends Claude Code's functionality

**Prompt**: The message or instruction you give to an AI

**Repository (Repo)**: A project folder tracked by git

**SDK (Software Development Kit)**: Tools for building programs (Claude Agent SDK)

**Session**: A conversation with Claude that maintains context

**Skill**: Reusable template for common tasks in Claude Code

**Subagent**: Specialized agent for specific types of tasks

**Terminal**: Text-based interface for controlling your computer

**Token**: Units that text is broken into for AI processing (~3/4 of a word)

**Tool**: Functions Claude can use (Read, Write, Edit, Bash, etc.)

**Virtual Environment**: Isolated Python environment for project dependencies

---

## Common Errors Reference

### Python Errors

#### SyntaxError: invalid syntax

**What it means**: Python can't understand your code structure

**Common causes**:
- Missing colon after `if`, `for`, `def`, etc.
- Unmatched parentheses or quotes
- Using `=` instead of `==` in comparisons

**Example**:
```python
# Wrong
if x > 5
    print("big")

# Right
if x > 5:
    print("big")
```

#### IndentationError: unexpected indent

**What it means**: Your spacing/indentation is wrong

**Common causes**:
- Mixing tabs and spaces
- Wrong number of spaces
- Inconsistent indentation

**Example**:
```python
# Wrong
def greet():
print("hello")

# Right
def greet():
    print("hello")
```

#### NameError: name 'x' is not defined

**What it means**: You're using a variable that doesn't exist

**Common causes**:
- Typo in variable name
- Forgot to create the variable
- Variable out of scope

**Example**:
```python
# Wrong
print(name)  # name doesn't exist yet

# Right
name = "Alice"
print(name)
```

#### TypeError: unsupported operand type(s)

**What it means**: You're doing an operation on incompatible types

**Common causes**:
- Adding number and string
- Wrong function arguments

**Example**:
```python
# Wrong
result = "5" + 3  # Can't add string and number

# Right
result = int("5") + 3  # Convert string to int first
# Or
result = "5" + str(3)  # Convert number to string
```

#### IndexError: list index out of range

**What it means**: You're trying to access a list position that doesn't exist

**Common causes**:
- Forgetting lists start at index 0
- List is shorter than you think

**Example**:
```python
# Wrong
fruits = ["apple", "banana"]
print(fruits[2])  # No third item!

# Right
print(fruits[1])  # Second item
# Or
print(fruits[-1])  # Last item, regardless of length
```

#### FileNotFoundError

**What it means**: Python can't find the file you're trying to open

**Common causes**:
- Wrong file path
- File doesn't exist
- Typo in filename

**Example**:
```python
# Wrong
with open("data.txt", "r") as f:  # File doesn't exist
    content = f.read()

# Right - check if file exists first
import os
if os.path.exists("data.txt"):
    with open("data.txt", "r") as f:
        content = f.read()
else:
    print("File doesn't exist!")
```

### Terminal Errors

#### command not found

**What it means**: The terminal doesn't know that command

**Common causes**:
- Typo in command name
- Software not installed
- Software not in PATH

**Fix**:
- Check spelling
- Install the software
- Add to PATH or use full path

#### permission denied

**What it means**: You don't have permission for that operation

**Common causes**:
- Trying to modify system files
- File doesn't have execute permission

**Fix**:
```bash
chmod +x script.sh  # Make file executable
# Or use sudo (carefully!)
```

#### No such file or directory

**What it means**: The file or folder doesn't exist at that path

**Common causes**:
- Typo in path
- Wrong current directory
- File was moved/deleted

**Fix**:
```bash
pwd  # Check where you are
ls   # See what's here
cd /correct/path  # Navigate to right place
```

### Git Errors

#### fatal: not a git repository

**What it means**: You're trying to use git in a folder that's not a git repository

**Fix**:
```bash
git init  # Initialize git in this folder
# Or navigate to a folder that is a git repo
```

#### error: failed to push some refs

**What it means**: Your push was rejected (remote has changes you don't)

**Fix**:
```bash
git pull  # Get remote changes first
git push  # Then push your changes
```

### Claude Code Errors

#### Context window exceeded

**What it means**: Too much text in the conversation

**Fix**:
- Use `/compact` to compress
- Start a fresh conversation
- Reference files by name instead of pasting content

#### Rate limit exceeded

**What it means**: Too many API requests in a short time

**Fix**:
- Wait a moment before retrying
- Reduce frequency of requests
- Check your API tier limits

#### Tool permission denied

**What it means**: Claude tried to use a tool that's not allowed

**Fix**:
- Adjust permission settings
- Use a different permission mode
- Explicitly allow the tool

---

## Tips for Debugging

### General Debugging Strategy

1. **Read the error message** - It usually tells you exactly what's wrong
2. **Check the line number** - Error messages show where the problem is
3. **Print/log values** - Use `print()` to see what variables contain
4. **Test incrementally** - Don't write a lot of code before testing
5. **Ask Claude for help** - Paste the error and code, ask for explanation

### Using Print Debugging

```python
def calculate_average(numbers):
    print(f"Input: {numbers}")  # See what we received

    total = sum(numbers)
    print(f"Total: {total}")  # Verify calculation

    count = len(numbers)
    print(f"Count: {count}")  # Check count

    average = total / count
    print(f"Average: {average}")  # See final result

    return average
```

### Using Python's Interactive Mode

Test code snippets:

```bash
python3
>>> 5 + 3
8
>>> name = "Alice"
>>> f"Hello, {name}"
'Hello, Alice'
```

### Using Claude for Debugging

```
I'm getting this error:
[paste error message]

Here's my code:
[paste code]

Can you:
1. Explain what the error means
2. Show me where the bug is
3. Explain why it's happening
4. Show me how to fix it
5. Help me prevent this type of error in the future
```

---

## Quick Reference

### Essential Terminal Commands

```bash
pwd                 # Where am I?
ls                  # What's here?
ls -la              # Detailed list
cd folder_name      # Go into folder
cd ..               # Go up one level
cd ~                # Go home
mkdir folder_name   # Create folder
touch file.txt      # Create empty file
cp source dest      # Copy file
mv source dest      # Move/rename file
rm file.txt         # Delete file (careful!)
cat file.txt        # Show file contents
code .              # Open VS Code here
```

### Essential Git Commands

```bash
git init            # Start git in folder
git status          # See what changed
git add .           # Stage all changes
git add file.txt    # Stage specific file
git commit -m "msg" # Save snapshot
git log             # View history
git push            # Upload to GitHub
git pull            # Download from GitHub
git clone url       # Copy a repository
```

### Essential Python Snippets

```python
# Reading user input
name = input("What's your name? ")

# Converting types
num = int("42")
text = str(42)
decimal = float("3.14")

# String formatting
name = "Alice"
age = 30
print(f"{name} is {age} years old")

# List operations
fruits = ["apple", "banana"]
fruits.append("orange")
first = fruits[0]
last = fruits[-1]

# Dictionary
person = {"name": "Alice", "age": 30}
print(person["name"])
person["city"] = "NYC"

# File reading
with open("data.txt", "r") as f:
    content = f.read()

# File writing
with open("output.txt", "w") as f:
    f.write("Hello, file!\n")

# Error handling
try:
    result = risky_operation()
except Exception as e:
    print(f"Error: {e}")
```

### Essential Claude Code Commands

```bash
claude                      # Start Claude
claude -c                   # Continue last session
claude -r SESSION_ID        # Resume specific session
claude --help               # Show help
claude --version            # Show version
claude mcp add SERVER       # Install MCP server
claude mcp list             # List MCP servers
/agents                     # Manage agents
/compact                    # Compress conversation
/help                       # Show commands
exit                        # Exit Claude
```

---

## Conclusion

You've completed your journey from complete beginner to AI agent developer. This guide has covered:

- **Mac and terminal basics** from scratch
- **Python programming** fundamentals through advanced concepts
- **Claude Code** usage from first conversation to custom agents
- **LLM understanding** and effective prompting
- **MCP integration** for extending capabilities
- **Agent development** with both CLI and SDK
- **Real-world projects** and best practices

### What You Can Do Now

You can:
- Write Python programs for real problems
- Use Claude Code as a powerful development partner
- Build autonomous agents that automate workflows
- Integrate AI into your own tools and projects
- Understand and work with AI/LLM technology
- Contribute to the Claude Code and AI agent ecosystem

### Keep in Touch

Remember:
- The community is here to support you
- Keep building and experimenting
- Share what you learn
- Help others on their journey

**Thank you for taking this journey!** Welcome to the world of AI agent development. The future is being built by people like you who are willing to learn and create.

Happy coding! 🚀

---

*This guide was created to help beginners enter the world of AI agent development. Share it, improve it, and pass it forward.*

*Last updated: 2026*