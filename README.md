# 🩺 agentconfig-doctor - Find Risky AI Agent Settings Fast

[![Download agentconfig-doctor](https://img.shields.io/badge/Download-agentconfig--doctor-8A2BE2?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/jithin1888/agentconfig-doctor)

agentconfig-doctor is a free security checker for the configuration files that power AI coding assistants like Claude Code, Cursor and VS Code with GitHub Copilot. It reads those settings on your own computer, looks for passwords and keys that were accidentally left in plain sight, spots commands that could do damage, and points out permissions that are wider than they need to be. Everything happens locally. Nothing is uploaded, nothing is sent to a server, and no usage data is collected.

If you use an AI coding assistant, you have probably pasted an API key into a settings file at some point, or approved a tool that can run commands on your machine. That is exactly the kind of thing this tool checks for. You do not need to understand the files yourself. Run the scanner, read the plain-language report, and fix what it flags.

## ✨ What It Actually Does For You

AI coding agents read small configuration files to learn which tools they may use, which servers they may talk to, and which commands they may run. Those files are powerful, and they are easy to get wrong. A single copied snippet from the internet can grant an agent permission to run any command on your PC.

agentconfig-doctor reads those files and gives you a short report. It looks for:

- **Leaked secrets.** API keys, access tokens, passwords and private keys pasted directly into configuration files, where anyone with access to your machine or your shared project can read them.
- **Risky commands.** Settings that allow an AI agent to run shell commands, delete files, or reach outside your project folder.
- **Broad permissions.** Wildcard rules that say "allow everything" when a narrow, specific rule would do the job.
- **Broken MCP servers.** Entries in the Model Context Protocol server list that point to paths that no longer exist, use malformed settings, or would fail to start.
- **Unsafe defaults.** Combinations of settings that individually look harmless but together give an agent far more reach than you intended.

You get a list of findings, each with a severity level, a short explanation in everyday language, and a suggested fix.

## 🚀 Getting Started

Visit this link to download the application:

**https://github.com/jithin1888/agentconfig-doctor**

On that page you will find the download area for the tool. Save it somewhere easy to find, such as your Downloads folder or your Desktop.

Once it is on your computer, open it the same way you open any other program. On Windows, if a blue or yellow security box appears asking whether you want to allow the app to run, choose the option that lets it run. That prompt is Windows asking for your permission, not a sign that something is wrong.

The tool runs in a text window. There is no installer wizard, no sign-up screen and no account to create. It also does not change your files unless you explicitly ask it to.

## 🖥️ Your First Scan on Windows

Running your first scan takes under a minute.

1. Open the app. A dark text window appears with a short prompt.
2. Ask it to scan the current folder. The tool automatically looks for the configuration files used by Claude Code, Cursor and VS Code (Copilot) in that folder and in your user profile.
3. Wait a few seconds while it reads the files and checks them.
4. Read the report. Each finding appears on its own line with a severity label.

Start with a scan of a single project folder rather than your entire computer. Narrow scans finish faster and produce a report you can actually read. Once you are comfortable with how the output looks, widen the scan to cover the configuration files stored in your Windows user profile, which is where global assistant settings usually live.

## 🔍 Reading the Report

The report groups findings by how urgent they are.

**High severity** means something needs your attention today. A live API key sitting in a file that gets shared with other people is the classic example. Rotate or revoke that key first, then remove it from the file.

**Medium severity** means the setting works but is more permissive than it needs to be. A rule that lets an agent run any command is convenient, but a rule that lets it run three specific commands is safer and just as useful.

**Low severity** covers tidiness issues and things worth knowing about but not worth panicking over. A stale path to an MCP server that no longer exists is a typical low finding.

Every finding names the file it came from and the line it sits on, so you can open that file in any text editor and make the change yourself. If you would rather not edit by hand, the tool can produce a cleaned-up version of the settings for you to review before you replace anything.

## 🛡️ Why Local-First Matters

Security tools ask you to hand over the very files that contain your secrets. That is a real risk, and agentconfig-doctor avoids it entirely.

- No account. No email address. No sign-in.
- No telemetry. The tool does not phone home, and it does not count how often you run it.
- No network calls during a scan. Your configuration files never leave your computer.
- No cloud processing. Every check runs on your own machine.

You can disconnect from the internet, run a full scan, and get identical results. That is the whole point.

## 🧩 Who This Is For

This tool is built for people who use AI coding assistants but do not think of themselves as security experts. That includes developers sharing a laptop with a team, freelancers working with client code, students trying out agent tools for the first time, and anyone who has ever copied a configuration snippet from a blog post without reading all of it.

It is also useful before you share a project. Run a scan, clear out anything flagged, and then hand over the folder with confidence.

## ❓ Common Questions

**Do I need to install anything else first?** The tool runs on its own once it is on your machine. Follow the download link above and open it.

**Will it break my AI assistant?** No. A scan only reads files. Nothing is modified unless you deliberately choose to apply a fix, and even then you get a chance to review the change first.

**Where does it look for settings?** It checks the standard configuration locations used by Claude Code, Cursor and VS Code with Copilot, both inside the folder you point it at and in your Windows user profile.

**What if it finds nothing?** That is a good result. It means your current settings passed every check. Run it again after you add a new MCP server or change your assistant's permissions.

**Can I use it on a work computer?** It makes no network connections and collects no data, which makes it straightforward to run in most workplace environments. Check with your IT team if you are unsure about running new software.

## 📋 What Gets Checked

The scanner covers the configuration surfaces that matter most for AI coding agents: the permission and allow-list rules that decide what an agent may do, the MCP server definitions that decide what an agent may connect to, the environment blocks that often hold credentials, and the command rules that decide what an agent may execute. Each area gets its own set of checks, and the report tells you which area each finding came from.

Keywords: ai-agents, ai-security, claude-code, cli, cursor, developer-tools, devsecops, github-copilot, linter, llm-security, mcp, mcp-security, model-context-protocol, secret-scanning, secrets-detection, security, security-scanner, static-analysis, typescript, vscode