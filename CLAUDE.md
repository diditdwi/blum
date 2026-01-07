# CLAUDE.md - Blum Crypto Bot Documentation

> **Last Updated:** 2026-01-07
> **Repository:** Blum Crypto Automation Bot
> **Language:** Python 3.x
> **Author:** @adearman

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Core Functionalities](#core-functionalities)
5. [Code Architecture](#code-architecture)
6. [API Endpoints](#api-endpoints)
7. [Configuration](#configuration)
8. [Development Workflows](#development-workflows)
9. [Code Conventions](#code-conventions)
10. [Security Considerations](#security-considerations)
11. [Guidelines for AI Assistants](#guidelines-for-ai-assistants)

---

## 🎯 Project Overview

This repository contains an automated bot for the **Blum Crypto** Telegram mini-app. The bot automates various tasks including farming, task completion, game playing, and referral claiming across multiple accounts.

### Features
- ✅ Auto Clear Task
- ✅ Auto Farming
- ✅ Auto Join Tribe
- ✅ Auto Claim Referrals
- ✅ Multi-Account Support
- ✅ Balance Tracking (All Accounts)
- ✅ Auto Game Playing with Points Claiming
- ✅ Daily Reward Collection

### Use Case
This bot is designed to automate repetitive tasks in the Blum Crypto Telegram application, allowing users to manage multiple accounts efficiently.

---

## 📁 Repository Structure

```
blum/
├── blum.py           # Main bot script (single-file application)
├── tgwebapp.txt      # Configuration file for Telegram Web App data
├── README.md         # Project README with installation instructions
└── .git/            # Git repository metadata
```

### File Descriptions

| File | Purpose | Lines of Code |
|------|---------|---------------|
| `blum.py` | Main automation script containing all bot logic | ~763 |
| `tgwebapp.txt` | Stores Telegram Web App initialization parameters (one per line) | Variable |
| `README.md` | Installation and usage instructions | ~26 |

---

## 🛠 Technology Stack

### Dependencies

```python
# Core Libraries
import argparse      # Command-line argument parsing
import random        # Random number generation for game points
import requests      # HTTP requests to Blum API
import time          # Delays and timing operations
import datetime      # Time calculations and formatting
import json          # JSON parsing and serialization

# Third-Party Libraries
from colorama import init, Fore, Style  # Terminal color output
from requests.structures import CaseInsensitiveDict  # HTTP headers
```

### Python Version
- **Required:** Python 3.6+
- **Recommended:** Python 3.8+

### External Dependencies
Install via pip:
```bash
pip install requests colorama
```

---

## ⚙️ Core Functionalities

### 1. Authentication & Token Management

**Functions:**
- `get_new_token(query_id)` - Obtains initial access token from Telegram Web App data
- `refresh_token(old_refresh_token)` - Refreshes expired tokens
- `get_user_info(token)` - Retrieves user information and validates token

**Flow:**
```
tgwebapp.txt → get_new_token() → Bearer Token → API Requests
                                      ↓
                             Expired? → refresh_token()
```

### 2. Farming System

**Functions:**
- `claim_balance(token)` - Claims accumulated farming rewards
- `start_farming(token)` - Initiates new farming session
- `get_balance(token)` - Retrieves current balance and farming status

**Logic:**
- Checks farming end time
- Claims when farming period expires
- Automatically starts new farming session

### 3. Task Management

**Functions:**
- `check_tasks(token)` - Lists all available tasks
- `start_task(token, task_id, title)` - Starts a task
- `claim_task(token, task_id, title)` - Claims task rewards
- `start_subtask(token, subtask_id, title)` - Starts subtasks
- `claim_subtask(token, subtask_id, title)` - Claims subtask rewards

**Behavior:**
- Only processes tasks with status `NOT_STARTED`
- Skips tasks with status `FINISHED`
- Supports nested subtasks

### 4. Game Automation

**Functions:**
- `play_game(token)` - Initiates game session
- `claim_game(token, game_id, points)` - Claims game rewards with random points

**Point Generation:**
```python
points = random.randint(256, 278)  # Random points per game
```

**Game Flow:**
1. Check available play passes (`playPasses`)
2. Start game session
3. Wait 10 seconds (simulate gameplay)
4. Claim with random points
5. Repeat until no passes remain

### 5. Referral System

**Functions:**
- `check_balance_friend(token)` - Checks claimable referral balance
- `claim_balance_friend(token)` - Claims referral rewards

**Conditions:**
- Only claims when `canClaim: true`
- Displays time until next claim if unavailable

### 6. Tribe Management

**Functions:**
- `check_tribe(token)` - Checks current tribe membership
- `join_tribe(token, tribe_id)` - Joins specified tribe

**Default Tribes:**
- Option 1: Ghalibie Lounge (`4cc96181-1cd3-4494-ae49-7b7cb0e81eff`)
- Option 2: PENCAIRAN BANSOS Public (`a4578390-4329-4663-b83a-4186d52abafc`)

### 7. Daily Rewards

**Function:**
- `check_daily_reward(token)` - Claims daily login rewards

**Status Codes:**
- `"same day"` - Already claimed today
- `"OK"` - Successfully claimed
- `400` - Already claimed or error

---

## 🏗 Code Architecture

### Design Pattern
**Single-File Monolithic Script**
- All functionality in one file
- Procedural programming style
- Global variables for state management

### Global State Variables

```python
total_balance_all_accounts = 0   # Accumulates balance across accounts
start_time = datetime.datetime.now()  # Bot uptime tracking
checked_tasks = {}  # Dictionary tracking which accounts have checked tasks
tribe_id = ""  # Selected tribe ID (set via user input)
```

### Main Execution Loop

```python
while True:  # Outer loop - continuous operation
    for index, query_id in enumerate(query_ids):  # Iterate accounts
        # Process each account
        token = get_new_token(query_id)
        # ... perform all operations ...

    # Wait 30 minutes before next cycle
    time.sleep(1800)
```

### Error Handling Strategy

1. **Retry Logic:** Most API functions retry 3-5 times on failure
2. **Exception Catching:** Broad try-except blocks with colorized error messages
3. **Graceful Degradation:** Continues to next account on individual failures
4. **Connection Errors:** Specific handling for `requests.exceptions.ConnectionError`

### HTTP Headers Pattern

All API requests use consistent headers:
```python
headers = {
    'Authorization': f'Bearer {token}',
    'accept': 'application/json, text/plain, */*',
    'accept-language': 'en-US,en;q=0.9',
    'origin': 'https://telegram.blum.codes',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...'
}
```

---

## 🌐 API Endpoints

### Base URLs
- **Gateway:** `https://gateway.blum.codes`
- **Game Domain:** `https://game-domain.blum.codes`
- **Frontend:** `https://telegram.blum.codes`

### Endpoint Map

| Endpoint | Method | Purpose | Function |
|----------|--------|---------|----------|
| `/v1/auth/provider/PROVIDER_TELEGRAM_MINI_APP` | POST | Get initial token | `get_new_token()` |
| `/v1/auth/refresh` | POST | Refresh token | `refresh_token()` |
| `/v1/user/me` | GET | User information | `get_user_info()` |
| `/api/v1/user/balance` | GET | User balance | `get_balance()` |
| `/api/v1/farming/claim` | POST | Claim farming | `claim_balance()` |
| `/api/v1/farming/start` | POST | Start farming | `start_farming()` |
| `/api/v1/tasks` | GET | List tasks | `check_tasks()` |
| `/api/v1/tasks/{id}/start` | POST | Start task | `start_task()` |
| `/api/v1/tasks/{id}/claim` | POST | Claim task | `claim_task()` |
| `/api/v1/game/play` | POST | Start game | `play_game()` |
| `/api/v1/game/claim` | POST | Claim game | `claim_game()` |
| `/v1/friends/balance` | GET | Referral balance | `check_balance_friend()` |
| `/v1/friends/claim` | POST | Claim referrals | `claim_balance_friend()` |
| `/api/v1/daily-reward?offset=-420` | POST | Daily reward | `check_daily_reward()` |
| `/api/v1/tribe/my` | GET | Current tribe | `check_tribe()` |
| `/api/v1/tribe/{id}/join` | POST | Join tribe | `join_tribe()` |

---

## ⚙️ Configuration

### tgwebapp.txt Format

Each line represents one account's Telegram Web App initialization data:

```
query_id=AAH...&user=%7B...  # Account 1
query_id=BBH...&user=%7B...  # Account 2
query_id=CCH...&user=%7B...  # Account 3
```

**Obtaining tgwebapp Data:**
1. Open Blum Bot in desktop browser
2. Press F12 (Developer Tools)
3. Go to Application → Storage → `__telegram__initParams`
4. Copy `tgWebAppData` value
5. Paste into `tgwebapp.txt` (one per line)

### Command-Line Arguments

```bash
python blum.py [OPTIONS]
```

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--task` | `y`/`n` | Interactive | Enable task checking and claiming |
| `--reff` | `y`/`n` | Interactive | Enable referral claiming |

**Examples:**
```bash
# Interactive mode (asks for input)
python blum.py

# Auto-mode with tasks and referrals enabled
python blum.py --task y --reff y

# Auto-mode with tasks disabled
python blum.py --task n --reff n
```

### Tribe Selection

On startup, user selects tribe:
- **Option 1:** Ghalibie Lounge (default)
- **Option 2:** Custom tribe (hardcoded to PENCAIRAN BANSOS)

**Note:** To use actual custom tribes, modify lines 44-47 in `blum.py:44-47`

---

## 🔄 Development Workflows

### Bot Execution Flow

```
START
  ↓
Parse CLI arguments
  ↓
Select Tribe
  ↓
Load query_ids from tgwebapp.txt
  ↓
┌─ MAIN LOOP ─────────────────────────┐
│  Print welcome message               │
│  For each account:                   │
│    1. Get/refresh token              │
│    2. Get user info                  │
│    3. Get balance                    │
│    4. Check/join tribe               │
│    5. Check farming status           │
│    6. Claim/start farming if ready   │
│    7. Check daily reward             │
│    8. Process tasks (if enabled)     │
│    9. Check/claim referrals          │
│   10. Play games (while passes > 0)  │
│  Print total balance                 │
│  Wait 30 minutes                     │
└─ REPEAT ───────────────────────────┘
```

### Timing Intervals

| Action | Interval | Location |
|--------|----------|----------|
| Account processing | Sequential | Main loop |
| Between API calls | 1 second | Various `time.sleep(1)` |
| Game play duration | 10 seconds | `blum.py:704` |
| Full cycle | 30 minutes (1800s) | `blum.py:750` |
| Failed claim retry | 5 seconds | Game loop |

### Error Recovery

```
API Call Failed
  ↓
Retry (up to 3-5 times)
  ↓
Still failing?
  ↓
Print error → Continue to next account
```

---

## 📝 Code Conventions

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Functions | `snake_case` | `get_user_info()` |
| Variables | `snake_case` | `balance_info` |
| Constants | `SCREAMING_SNAKE_CASE` | N/A (no constants) |
| Global vars | `snake_case` | `total_balance_all_accounts` |

### Console Output Patterns

Uses `colorama` for colored terminal output:

```python
# Success messages
print(f"{Fore.GREEN+Style.BRIGHT}Success message")

# Error messages
print(f"{Fore.RED+Style.BRIGHT}Error message")

# Info messages
print(f"{Fore.YELLOW+Style.BRIGHT}Info message")

# Highlights
print(f"{Fore.CYAN+Style.BRIGHT}Highlight message")

# User prompts
print(f"{Fore.BLUE+Style.BRIGHT}Prompt message")
```

### Print Statement Patterns

```python
# Inline updates (same line)
print(f"\r{Fore.YELLOW}Updating...", end="", flush=True)

# New line output
print(f"{Fore.GREEN}Complete", flush=True)

# Progress indicators
print(f"\r{Fore.CYAN}Processing {index}/{total}", end="", flush=True)
```

### Function Structure Pattern

```python
def api_function(token, param1, param2):
    """Typical API function pattern"""

    # 1. Define headers
    headers = {
        'Authorization': f'Bearer {token}',
        # ... other headers
    }

    # 2. Try-except block with retries
    try:
        response = requests.METHOD(url, headers=headers, data=data)

        # 3. Check status code
        if response.status_code == 200:
            return response.json()
        else:
            print(f"{Fore.RED+Style.BRIGHT}Error message")
            return None

    # 4. Handle exceptions
    except requests.exceptions.ConnectionError as e:
        print(f"{Fore.RED+Style.BRIGHT}Connection error: {e}")
    except Exception as e:
        print(f"{Fore.RED+Style.BRIGHT}Error: {e}")

    return None
```

### Language Usage

- **Primary:** Python 3.x
- **Comments:** Mixed Indonesian and English
- **Variable names:** English
- **Console output:** Mixed Indonesian and English
- **Function names:** English

---

## 🔒 Security Considerations

### Authentication Tokens

⚠️ **CRITICAL:** Tokens in `tgwebapp.txt` grant full account access

**Best Practices:**
- Never commit `tgwebapp.txt` to version control
- Store tokens securely (encrypted if possible)
- Rotate tokens regularly
- Use separate accounts for testing

### API Rate Limiting

**Current Implementation:**
- 1-second delays between most API calls
- 3-5 retry attempts on failures
- 30-minute cycles for full account processing

**Recommendations:**
- Don't reduce sleep intervals below 1 second
- Monitor for HTTP 429 (Too Many Requests) responses
- Implement exponential backoff for retries

### Input Validation

⚠️ **GAPS IDENTIFIED:**
- No validation of `tgwebapp.txt` format
- No sanitization of API responses before use
- Direct use of API values in calculations

**AI Assistant Guidelines:**
- Add input validation when modifying token handling
- Validate JSON structure before accessing nested keys
- Use `.get()` method for dictionary access (already partially implemented)

### Hardcoded Values

**Security-Sensitive:**
- User-Agent strings (lines 67, 115, 142, etc.)
- API endpoints (hardcoded URLs)
- Tribe IDs (lines 42, 47)

**Recommendations:**
- Move to configuration file
- Environment variables for sensitive data

---

## 🤖 Guidelines for AI Assistants

### When Modifying This Code

#### ✅ DO:

1. **Preserve existing error handling patterns**
   - Maintain try-except structure
   - Keep retry logic for API calls
   - Continue using colorama for output consistency

2. **Maintain backward compatibility**
   - Don't change `tgwebapp.txt` format without migration
   - Keep existing command-line arguments
   - Preserve function signatures

3. **Follow established patterns**
   - Use same HTTP header structure
   - Match existing naming conventions
   - Maintain color coding scheme

4. **Add validation**
   - Validate API responses before using
   - Check dictionary keys exist before access
   - Validate user input

5. **Improve error messages**
   - Make errors more descriptive
   - Include context (account index, function name)
   - Add suggestions for resolution

6. **Consider multi-account implications**
   - Changes affect ALL accounts in loop
   - Test with single account first
   - Ensure state doesn't leak between accounts

#### ❌ DON'T:

1. **Break existing workflows**
   - Don't remove command-line arguments
   - Don't change file formats without migration
   - Don't alter API endpoint patterns

2. **Introduce security vulnerabilities**
   - Don't log tokens to console
   - Don't commit credentials
   - Don't bypass authentication

3. **Add unnecessary complexity**
   - Avoid OOP refactoring unless requested
   - Don't split into multiple files without reason
   - Keep single-file architecture unless scaling needed

4. **Reduce reliability**
   - Don't remove retry logic
   - Don't eliminate error handling
   - Don't skip validation steps

5. **Ignore existing patterns**
   - Don't introduce new output methods
   - Don't use different HTTP libraries
   - Don't change time calculation approaches

### Common Modification Scenarios

#### Adding New Feature

```python
# 1. Create function following existing pattern
def new_feature(token, param):
    headers = {
        'Authorization': f'Bearer {token}',
        # ... standard headers ...
    }

    try:
        response = requests.get(url, headers=headers)
        if response.status_code == 200:
            return response.json()
        else:
            print(f"{Fore.RED+Style.BRIGHT}Failed to execute new feature")
            return None
    except Exception as e:
        print(f"{Fore.RED+Style.BRIGHT}Error: {e}")
        return None

# 2. Add to main loop (around line 558-745)
# 3. Add status output with appropriate color
# 4. Handle errors gracefully
```

#### Modifying API Endpoint

```python
# Before:
url = 'https://game-domain.blum.codes/api/v1/endpoint'

# After (if endpoint changes):
url = 'https://game-domain.blum.codes/api/v2/endpoint'

# Update function docstring
# Test with single account
# Verify response structure unchanged
```

#### Adding Configuration Option

```python
# 1. Add to argparse (around line 16-34)
parser.add_argument('--new-option', type=str, choices=['y', 'n'],
                   help='Description')

# 2. Add interactive prompt if None
if args.new_option is None:
    option_input = input("Prompt? (y/n, default n): ").strip().lower()
    args.new_option = option_input if option_input in ['y', 'n'] else 'n'

# 3. Use in main loop
if args.new_option == 'y':
    # Execute feature
```

### Debugging Assistance

#### Common Issues and Solutions

| Issue | Diagnosis | Solution |
|-------|-----------|----------|
| "Token is invalid" | Token expired | Check `refresh_token()` implementation |
| "Gagal mendapatkan saldo" | API unreachable | Check network/API endpoint |
| "Game session not finished" | Game timing | Increase wait time (line 704) |
| All accounts fail | `tgwebapp.txt` format | Validate format, one query per line |
| Tasks not claiming | Already claimed | Check task status in response |

#### Adding Debug Output

```python
# Add detailed logging for specific account
if index == 1:  # Debug first account
    print(f"{Fore.MAGENTA}DEBUG: Response = {response.json()}")
    print(f"{Fore.MAGENTA}DEBUG: Status = {response.status_code}")
```

### Testing Recommendations

1. **Single Account Test:**
   - Create test `tgwebapp.txt` with one account
   - Run full cycle
   - Verify all features work

2. **Multi-Account Test:**
   - Test with 2-3 accounts
   - Check state isolation
   - Verify balance tracking

3. **Error Scenarios:**
   - Invalid token
   - Network failure
   - API changes
   - Empty `tgwebapp.txt`

4. **Timing Verification:**
   - Check farming claim timing
   - Verify game play intervals
   - Test referral claim cooldowns

### Code Review Checklist

Before suggesting modifications:

- [ ] Does it maintain single-file architecture?
- [ ] Are HTTP headers consistent?
- [ ] Is error handling present?
- [ ] Does it use colorama for output?
- [ ] Are delays appropriate (>= 1 second)?
- [ ] Is it tested with multiple accounts?
- [ ] Does it handle token refresh?
- [ ] Are variable names in English?
- [ ] Is it compatible with Python 3.6+?
- [ ] Does it follow existing patterns?

---

## 📊 Performance Characteristics

### Memory Usage
- **Low:** Single-file script, minimal state
- **Per Account:** ~1-2 KB (token + metadata)
- **Total:** < 10 MB for typical usage

### Network Usage
- **Per Account Per Cycle:** ~50-100 API calls
- **Data Transfer:** ~100-500 KB per account per cycle
- **Peak:** During game play (multiple rapid calls)

### CPU Usage
- **Minimal:** Mostly I/O waiting
- **Peaks:** JSON parsing, string formatting

### Execution Time
- **Per Account:** 2-5 minutes (depends on game passes)
- **Full Cycle (10 accounts):** 20-50 minutes
- **Idle Time:** 30 minutes between cycles

---

## 🔄 Git Workflow

### Branch Strategy
- **Main Branch:** Stable releases
- **Feature Branches:** `claude/feature-name-XXXXX` pattern

### Commit Message Convention

```bash
# Format: <type>: <description>

# Examples:
git commit -m "feat: add automatic token refresh"
git commit -m "fix: handle game session timeout"
git commit -m "docs: update CLAUDE.md with new features"
git commit -m "refactor: improve error handling in claim_task"
```

### Making Changes

```bash
# 1. Ensure you're on the correct branch
git checkout claude/add-claude-documentation-mGSWN

# 2. Make changes to code

# 3. Test thoroughly with single account

# 4. Commit changes
git add blum.py
git commit -m "feat: add new feature"

# 5. Push to branch
git push -u origin claude/add-claude-documentation-mGSWN
```

---

## 📚 Additional Resources

### Related Documentation
- Blum Crypto Telegram: https://t.me/blum
- Developer Channel: https://t.me/ghalibie
- Referral Link: https://t.me/blum/app?startapp=ref_lHZLjPuq0F

### External Dependencies Docs
- **Requests:** https://requests.readthedocs.io/
- **Colorama:** https://pypi.org/project/colorama/
- **Argparse:** https://docs.python.org/3/library/argparse.html

### Python Resources
- **Datetime:** https://docs.python.org/3/library/datetime.html
- **JSON:** https://docs.python.org/3/library/json.html
- **Random:** https://docs.python.org/3/library/random.html

---

## 🎓 Learning Path for New Contributors

### Beginner Level
1. Understand Python basics (variables, functions, loops)
2. Learn HTTP requests and REST APIs
3. Understand JSON structure and parsing
4. Familiarize with command-line arguments

### Intermediate Level
1. Study the main loop execution flow
2. Understand token authentication and refresh
3. Learn error handling patterns
4. Practice reading API documentation

### Advanced Level
1. Optimize API call patterns
2. Implement advanced error recovery
3. Add new features following existing patterns
4. Contribute improvements to core logic

---

## ⚡ Quick Reference

### Most Modified Functions
- `blum.py:558-745` - Main account processing loop
- `blum.py:36-51` - Tribe selection logic
- `blum.py:690-744` - Game playing loop

### Critical Configuration Lines
- `blum.py:551` - Reading `tgwebapp.txt`
- `blum.py:750` - Wait interval (30 minutes)
- `blum.py:705` - Game play points range

### Common Entry Points for Features
- **Before account loop:** `blum.py:555` (initialization)
- **Per account:** `blum.py:558-745` (account processing)
- **After all accounts:** `blum.py:746` (summary)

---

## 📞 Support & Contribution

### Getting Help
- Telegram Channel: https://t.me/ghalibie
- GitHub Issues: (if repository public)

### Contributing
- Follow existing code patterns
- Test with single account first
- Add appropriate error handling
- Update this CLAUDE.md if adding features

### License & Attribution
- **Author:** @adearman
- **License:** Not specified (assumed personal use)
- **Attribution:** Required for derivative works

---

**Document Version:** 1.0
**Compatibility:** Blum Crypto Bot v1.0 (January 2026)
**Maintained By:** AI Assistant Documentation Team
