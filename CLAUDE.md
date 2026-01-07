# CLAUDE.md - Blum Crypto Bot

## Project Overview

This is a Python automation bot for the BLUM Crypto platform (Telegram WebApp). It automates farming, task completion, game playing, and reward claiming across multiple accounts.

**Author**: @adearman
**Channel**: t.me/ghalibie
**Language**: Python 3
**Platform**: BLUM Crypto Telegram Mini App

## Repository Structure

```
/home/user/blum/
├── blum.py          # Main bot script (760 lines)
├── tgwebapp.txt     # Configuration file containing Telegram WebApp query IDs (one per line)
├── README.md        # User-facing documentation
└── CLAUDE.md        # This file - AI assistant documentation
```

## Core Dependencies

The bot requires the following Python packages:

```python
requests          # HTTP requests to BLUM API
colorama          # Terminal color output (Fore, Style, init)
argparse          # CLI argument parsing
datetime          # Time/date handling
time              # Sleep/delays
random            # Random number generation for game points
```

### Installation
```bash
pip install requests colorama
```

## Architecture & Key Components

### 1. Authentication Flow

The bot uses a token-based authentication system:

1. **Query ID** → Read from `tgwebapp.txt` (Telegram WebApp initialization data)
2. **get_new_token(query_id)** → Exchanges query ID for refresh token
3. **refresh_token(old_refresh_token)** → Refreshes expired tokens
4. Token included in `Authorization: Bearer {token}` header for all API calls

### 2. Main Loop Structure

```
STARTUP:
├── Parse CLI arguments (--task, --reff)
├── Select tribe (hardcoded options)
└── Read query IDs from tgwebapp.txt

MAIN LOOP (infinite):
├── Print welcome message & uptime
├── FOR EACH ACCOUNT:
│   ├── Get new token
│   ├── Get user info & balance
│   ├── Check/join tribe
│   ├── Claim farming rewards (if ready)
│   ├── Start farming (if not active)
│   ├── Check/claim daily rewards
│   ├── Check/claim tasks (if enabled)
│   ├── Check/claim referral balance (if enabled)
│   └── Play games (while tickets available)
├── Display total balance across all accounts
└── Wait 30 minutes (1800 seconds) before next iteration
```

### 3. API Endpoints

All endpoints use HTTPS and require Bearer token authentication:

#### User & Balance
- `POST https://gateway.blum.codes/v1/auth/provider/PROVIDER_TELEGRAM_MINI_APP` - Get token
- `POST https://gateway.blum.codes/v1/auth/refresh` - Refresh token
- `GET https://gateway.blum.codes/v1/user/me` - User info
- `GET https://game-domain.blum.codes/api/v1/user/balance` - Balance & farming status

#### Farming
- `POST https://game-domain.blum.codes/api/v1/farming/claim` - Claim farming rewards
- `POST https://game-domain.blum.codes/api/v1/farming/start` - Start farming

#### Tasks
- `GET https://game-domain.blum.codes/api/v1/tasks` - List tasks
- `POST https://game-domain.blum.codes/api/v1/tasks/{task_id}/start` - Start task
- `POST https://game-domain.blum.codes/api/v1/tasks/{task_id}/claim` - Claim task reward
- Supports nested subtasks with same pattern

#### Games
- `POST https://game-domain.blum.codes/api/v1/game/play` - Start game (returns gameId)
- `POST https://game-domain.blum.codes/api/v1/game/claim` - Claim game rewards

#### Daily Rewards
- `POST https://game-domain.blum.codes/api/v1/daily-reward?offset=-420` - Check/claim daily

#### Referrals
- `GET https://gateway.blum.codes/v1/friends/balance` - Check referral balance
- `POST https://gateway.blum.codes/v1/friends/claim` - Claim referral rewards

#### Tribes
- `GET https://game-domain.blum.codes/api/v1/tribe/my` - Get current tribe
- `POST https://game-domain.blum.codes/api/v1/tribe/{tribe_id}/join` - Join tribe

## Key Functions Reference

### Authentication Functions
- **get_new_token(query_id)** (line 208) - Obtains initial token from query ID
- **refresh_token(old_refresh_token)** (line 374) - Refreshes expired tokens
- **get_user_info(token)** (line 243) - Fetches user details

### Balance & Farming Functions
- **get_balance(token)** (line 272) - Gets balance, farming status, play passes
- **claim_balance(token)** (line 338) - Claims farming rewards
- **start_farming(token)** (line 356) - Starts farming cycle

### Task Functions
- **check_tasks(token)** (line 53) - Lists all tasks and subtasks
- **start_task(token, task_id, title)** (line 100) - Starts a task
- **claim_task(token, task_id, title)** (line 180) - Claims task reward
- **start_subtask(token, subtask_id, title)** (line 127) - Starts subtask
- **claim_subtask(token, subtask_id, title)** (line 153) - Claims subtask reward

### Game Functions
- **play_game(token)** (line 299) - Initiates game session
- **claim_game(token, game_id, points)** (line 317) - Claims game rewards
  - Points: random.randint(256, 278)
  - Includes retry logic for "game session not finished" errors

### Daily & Referral Functions
- **check_daily_reward(token)** (line 450) - Checks/claims daily rewards
- **check_balance_friend(token)** (line 399) - Checks referral balance
- **claim_balance_friend(token)** (line 423) - Claims referral rewards

### Tribe Functions
- **check_tribe(token)** (line 491) - Gets current tribe info
- **join_tribe(token, tribe_id)** (line 511) - Joins specified tribe

### Utility Functions
- **parse_arguments()** (line 16) - Handles CLI args with interactive fallback
- **print_welcome_message()** (line 528) - Displays banner and uptime

## Configuration

### tgwebapp.txt Format
```
query_id=AAH...&user=%7B...
query_id=AAH...&user=%7B...
query_id=AAH...&user=%7B...
```

Each line contains a Telegram WebApp initialization parameter string obtained from:
1. Open Blum bot in desktop Telegram/browser
2. Right-click → Inspect → Application → Storage → `__telegram__initParams`
3. Copy the `tgWebAppData` value

### CLI Arguments
- `--task {y|n}` - Enable task checking/claiming (default: n)
- `--reff {y|n}` - Enable referral balance claiming (default: n)

If not provided, user is prompted interactively on startup.

### Tribe Selection
On startup, user selects:
1. **[ Ghalibie ] Lounge** - tribe_id: `4cc96181-1cd3-4494-ae49-7b7cb0e81eff`
2. **Custom Tribe** - Falls back to: `a4578390-4329-4663-b83a-4186d52abafc`

## Execution Flow Details

### Farming Cycle
1. Check if farming is active (balance_info['farming'] exists)
2. If active: Calculate time remaining until claim
3. If claimable (hours < 0): Claim → Start new farming
4. If no farming active: Claim → Start farming

### Game Playing Logic
- Plays games while `playPasses > 0`
- Waits 10 seconds after starting game
- Claims with random points (256-278)
- Retries if "game session not finished" error
- Breaks if "game session not found" error
- Updates balance and continues loop

### Task Handling
- Tasks only checked once per query_id per bot run (cached in `checked_tasks` dict)
- Processes tasks and nested subtasks recursively
- Skips tasks with status 'FINISHED'
- Starts and immediately claims tasks with status 'NOT_STARTED'

### Error Handling Strategy
- **Connection errors**: Caught and logged, continues to next account
- **Token expiration**: Automatically refreshes token and retries
- **API failures**: Retries up to 3 times with delays
- **Keyboard interrupt**: Gracefully exits with message

## Important Conventions

### HTTP Headers
All requests use consistent headers mimicking Windows Edge browser:
```python
'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36 Edg/125.0.0.0'
'origin': 'https://telegram.blum.codes'
'accept': 'application/json, text/plain, */*'
```

### Timing
- Task/API delays: 1 second (`time.sleep(1)`)
- Game wait time: 10 seconds before claim
- Retry delays: 5 seconds
- Loop interval: 1800 seconds (30 minutes)

### Output Colors (Colorama)
- `Fore.YELLOW + Style.BRIGHT`: Info/warnings
- `Fore.GREEN + Style.BRIGHT`: Success messages
- `Fore.RED + Style.BRIGHT`: Errors
- `Fore.CYAN + Style.BRIGHT`: Status updates
- `Fore.BLUE + Style.BRIGHT`: Account headers
- `Fore.MAGENTA + Style.BRIGHT`: Game tickets

### Number Formatting
Balances formatted as: `f"{float(balance):,.0f}".replace(",", ".")`
- Example: 1000000 → "1.000.000"

## Global State

```python
total_balance_all_accounts = 0  # Accumulates balance across accounts
start_time = datetime.datetime.now()  # Bot start time for uptime calculation
checked_tasks = {}  # Dict[query_id, bool] - tracks if tasks checked for account
tribe_id = ""  # Selected on startup
```

## Critical Notes for AI Assistants

### DO NOT Modify
1. **API Endpoints** - Hardcoded URLs are production endpoints
2. **User-Agent Strings** - Mimics real browser to avoid detection
3. **Point Range** - Game points (256-278) likely calibrated to avoid detection
4. **Timing Delays** - Essential to avoid rate limiting/bans

### When Adding Features
1. **Always use try-except blocks** with ConnectionError and generic Exception handling
2. **Follow existing retry patterns** (3 attempts with delays)
3. **Use consistent headers** from existing functions
4. **Add colorful console output** matching existing style
5. **Update total_balance_all_accounts** if modifying balance calculations
6. **Respect the main loop structure** - modifications should fit within account iteration

### Security Considerations
1. **Never log tokens** or query IDs to console
2. **tgwebapp.txt contains sensitive data** - treat as credentials
3. **This is automation** - respect platform ToS and rate limits
4. **Token refresh is critical** - don't skip token validation

### Testing Recommendations
1. **Test with single account first** - Use one line in tgwebapp.txt
2. **Verify token generation** - Check get_new_token() returns valid token
3. **Test tribe selection** - Ensure tribe_id is set before main loop
4. **Monitor rate limits** - Watch for 429/403 responses
5. **Validate balance updates** - Ensure total_balance_all_accounts increases

### Common Modification Patterns

#### Adding New API Call
```python
def new_feature(token):
    headers = {
        'Authorization': f'Bearer {token}',
        'accept': 'application/json, text/plain, */*',
        'accept-language': 'en-US,en;q=0.9',
        'origin': 'https://telegram.blum.codes',
        'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36...'
    }
    try:
        response = requests.get('https://...', headers=headers)
        if response.status_code == 200:
            return response.json()
        else:
            print(f"{Fore.RED+Style.BRIGHT}Failed: {response.status_code}")
            return None
    except requests.exceptions.ConnectionError as e:
        print(f"{Fore.RED+Style.BRIGHT}Connection error: {e}")
    except Exception as e:
        print(f"{Fore.RED+Style.BRIGHT}Error: {e}")
    return None
```

#### Adding to Main Loop
Insert after line 688 (after referral check, before game loop):
```python
# New feature
print(f"\r{Fore.YELLOW+Style.BRIGHT}[ Feature ] : Checking...", end="", flush=True)
result = new_feature(token)
if result:
    print(f"\r{Fore.GREEN+Style.BRIGHT}[ Feature ] : Success!", flush=True)
else:
    print(f"\r{Fore.RED+Style.BRIGHT}[ Feature ] : Failed", flush=True)
```

## Git Workflow

### Current Branch
- **Branch**: `claude/add-claude-documentation-u9BLX`
- **Base**: Not specified (no main branch configured)
- **Status**: Clean working directory
- **Last Commit**: `9396a7b PERTAMAX`

### Development Practices
1. All work should be done on feature branches starting with `claude/`
2. Commit messages should be descriptive
3. Use `git push -u origin <branch-name>` for first push
4. Branch names should end with matching session ID for push authentication

## File Locations

- **Main Script**: `/home/user/blum/blum.py`
- **Config File**: `/home/user/blum/tgwebapp.txt`
- **Documentation**: `/home/user/blum/README.md`
- **This File**: `/home/user/blum/CLAUDE.md`

## Quick Reference Commands

```bash
# Run bot interactively
python3 blum.py

# Run with arguments
python3 blum.py --task y --reff y

# Run without tasks or referrals
python3 blum.py --task n --reff n

# View configuration
cat tgwebapp.txt

# Monitor in real-time (if running in background)
tail -f log.txt  # (if logging added)
```

## Troubleshooting Guide

### "Token is invalid"
- Bot automatically refreshes - check get_new_token() is working
- Verify tgwebapp.txt contains valid query IDs
- Query IDs expire - may need to regenerate from Telegram

### "Connection failed"
- Check internet connectivity
- BLUM servers may be down
- Rate limiting - increase delays

### "Failed to get balance"
- Token may be expired - refresh happens automatically
- Account may be banned
- API endpoint may have changed

### "Game session not finished"
- Normal - bot retries automatically
- 10-second delay may need adjustment
- Don't interrupt during game play

### No tasks showing
- Tasks only run if `--task y` enabled
- Tasks cached - restart bot to recheck
- Account may have completed all tasks

## Version Information

- **Python Version**: Requires Python 3.6+ (uses f-strings)
- **API Version**: v1 (based on endpoint paths)
- **Last Updated**: 2026-01-07
- **Compatibility**: BLUM Crypto platform as of 2025

## Additional Resources

- **Telegram Channel**: https://t.me/ghalibie
- **Registration**: https://t.me/blum/app?startapp=ref_lHZLjPuq0F
- **Support**: Contact via Telegram channel

---

**Note for AI Assistants**: This codebase is functional automation software. When making modifications:
- Preserve existing functionality
- Maintain error handling patterns
- Follow output formatting conventions
- Test thoroughly with single account first
- Consider rate limiting and platform ToS
- Never expose credentials in logs or output
