# Ticket Work Flow Agent

Takes a Jira ticket through a dependency check, an impact check, implementation, unit tests
with coverage, and a code review, using [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
You approve every step.

- Reads the ticket through a **Jira MCP server** that you add to Claude Code. The agent
  stores no Jira password or API token.
- Runs on **Linux, macOS and Windows**.
- Is a single Bash script with no packages to install.

![How a ticket moves through the agent](docs/images/workflow.svg)

## What you need

| Need | Notes |
|---|---|
| Bash 4 or newer | Linux: already there. macOS: `brew install bash` (the script switches to it by itself). Windows: Git Bash, which comes with [Git for Windows](https://git-scm.com/download/win) |
| git | Usually already there. `check` tells you how to install it if it is missing |
| Claude Code, signed in | Installed for your user automatically if it is missing |
| A Jira MCP server | See [Connect Jira](#connect-jira) |
| Node.js 18 or newer | Optional. Counts tokens and works out coverage of the changed lines |
| Chrome | Only for frontend tests that run in a browser (Karma) |
| PHP and Composer | Only for backend (`BE`) tickets. Xdebug or PCOV for coverage |

Your project must already build and run its tests on your machine.

On Windows, run everything in **Git Bash**, not PowerShell or CMD. Claude Code uses Git Bash on
Windows anyway. WSL works too and counts as Linux.

## Set up (once)

1. Open a terminal in the folder that holds your projects and clone this repository into
   a folder named `ticket-agent`:

       git clone https://github.com/mihirbagade/ticketpilot.git ticket-agent

   You get this layout:

       Workspace/
         ticket-agent/
         my-frontend/
         my-backend/

2. [Connect Jira](#connect-jira).

3. From `Workspace`, run:

       bash ticket-agent/ticket-flow.sh check

   The first run creates `Workspace/agent.env` with the default settings, installs Claude
   Code if it is missing, and opens the Claude sign-in if you are not signed in. Fix any
   `MISSING` line and run `check` again. When everything is set up, it prints
   **Ready. This machine is set up.**

The screenshots below show example output.

### Windows (Git Bash in Windows Terminal)

Open **Git Bash** from the Start menu, or choose it as the profile in Windows Terminal. Do not use
PowerShell or CMD.

![Installing on Windows with Git Bash](docs/images/install-windows.svg)

### macOS (Terminal)

Install a newer bash once with [Homebrew](https://brew.sh). The script switches to it by itself.

![Installing on macOS](docs/images/install-macos.svg)

### Linux (Ubuntu, Fedora, Debian and others)

`claude mcp list` should show the Jira server as **Connected** after you sign in to it
(see [Connect Jira](#connect-jira)).

![Installing on Linux](docs/images/install-linux.svg)

## Connect Jira

The agent reads tickets with Claude Code's MCP support. Set this up once.

### Option A: Atlassian's remote MCP server (Jira Cloud)

1. Add the server for your user:

       claude mcp add --scope user --transport http atlassian https://mcp.atlassian.com/v2/mcp

   Atlassian changes this address from time to time. If it does not work, look up the
   current one in Atlassian's documentation for its remote MCP server.

2. Sign in: run `claude`, type `/mcp`, choose `atlassian`, then **Authenticate**. Your browser
   opens Atlassian's sign-in page. Allow access, go back to the terminal and type `/exit`.

3. The default `JIRA_MCP_SERVER=atlassian` in `agent.env` already matches. Nothing to change.

### Option B: the Atlassian connector of your claude.ai account

If you connected Atlassian in claude.ai (Settings > Connectors), Claude Code can use it too.

1. Run `claude mcp list` and find its name, for example `claude.ai Atlassian`.
2. Put that name in `agent.env`:

       JIRA_MCP_SERVER=claude.ai Atlassian

Connectors from claude.ai do not load when `ANTHROPIC_API_KEY` is set. The agent warns you about this.

### Option C: any other Jira MCP server

Any server works if it has a tool that reads one issue, for example the open source
`mcp-atlassian` server, which also works with Jira Server and Data Center. Add it with
`claude mcp add`, then set in `agent.env`:

    JIRA_MCP_SERVER=<its name in claude mcp list>
    JIRA_MCP_TOOLS=<its read tool names, separated by spaces>

### How the fetch works

Before each stage, the agent runs `claude -p` once in an empty folder. That run may use only
the read-only tools listed in `JIRA_MCP_TOOLS`. Every other tool is blocked, including
editing, shell commands, web access and any Jira tool that changes something. Claude writes
the ticket as Markdown to `ticket.md`: title, type and status, description, matching custom
fields, Figma links, related tickets, attachment names and comments.

Claude copies the ticket rather than reading it through a fixed API, so the formatting can
differ slightly between two fetches. To tell whether the ticket really changed, the agent
compares only the letters and digits of the text. Moving the ticket on the board does not
count as a change. When the agent says the ticket changed, it shows the differences, so you can check them.

## Settings (`agent.env`)

| Setting | Default | Use |
|---|---|---|
| `JIRA_MCP_SERVER` | `atlassian` | Name of the Jira MCP server in `claude mcp list` |
| `JIRA_SITE` | empty | Your site, for example `yourcompany.atlassian.net`, if your account can reach several |
| `JIRA_PROJECT_KEY` | empty | With `ABC`, typing `123` means `ABC-123` |
| `JIRA_EXTRA_FIELDS` | `acceptance\|steps\|expected\|actual\|environment` | Custom fields to copy, matched on the field name |
| `JIRA_MCP_TOOLS` | Atlassian and `mcp-atlassian` read tools | Tools the fetch may use |

`agent.env` holds no secret, but it is personal, so it is kept out of Git.

## Run

    bash ticket-agent/ticket-flow.sh FE ABC-123 "my-frontend"
    bash ticket-agent/ticket-flow.sh BE ABC-123 "my-backend"

- `FE`: a frontend project with `package.json` (Angular, React, Vue and so on).
- `BE`: a PHP project with `composer.json` (Symfony, Laravel or plain PHP). Claude follows
  the PHP version in `composer.json`.
- The project can be a folder name next to `ticket-agent` or a full path.

Choose a stage in the menu:

| Menu | What happens |
|---|---|
| 1) Code dependency check | What the ticket touches, what uses it, and the existing conditions |
| 2) Impact check | Impact report from a template, with Figma designs if the ticket links any |
| 3) Implementation | Questions, your changes to the plan, `approve plan`, then step by step edits |
| 4) Implementation with unit tests | 3, then tests for the changed code |
| 5) Unit tests only | Tests and coverage of the changed lines |
| 6) Code review | `/code-review` plus a check against the ticket, then the fixes you choose |
| 7) Reopen a stage | Start a stage again. Earlier files are renamed, never deleted |
| 8) Improvement | Small changes you ask for yourself |
| 9) Project notes | Create `CLAUDE.md` or refresh what the agent has learned about the project |

**Step 1: start the ticket.** The agent reads the ticket from Jira, saves it, and shows the
menu with the state of each stage:

![Running a ticket: fetch from Jira and the stage menu](docs/images/run-ticket.svg)

Any earlier stage that is missing runs first, in the same Claude session. Claude stops only
for your answers and for permission prompts.

**Step 2: approve the plan.** Before it changes any code, Claude shows the plan and waits for
`approve plan`. It also waits for `approve C1` (with the real ID) before it changes an
existing condition you gave no instruction about:

![Approving the plan and a condition change inside Claude Code](docs/images/approve-plan.svg)

**Step 3: see the result.** Type `/exit` when Claude says the last phase is finished. A
**SUCCESS** screen with a summary appears, or **NOT FINISHED YET** if work is left:

![Result screen after a stage is finished](docs/images/result.svg)

| How you leave | What you see |
|---|---|
| `/exit`, Ctrl+C or Ctrl+D in Claude | The result screen, then the menu |
| `0`, Ctrl+C or Ctrl+D at the menu | The last result screen once more |
| Closing the terminal window while Claude is open | The result is saved and shown the next time you run the same ticket |

## Improvement (menu 8)

Use it for small changes you want to ask for yourself, such as a text, a label or a quick fix
after review. Claude opens with the ticket as background and waits for you.

- It needs no plan and no earlier stage, and it works on a ticket at any point.
- Every edit shows a permission prompt, secret files stay blocked, and nothing is committed.
- If your request says what to do with an existing condition, Claude does that. If it does not,
  Claude waits for `approve` and the file and line. A SENSITIVE change waits for `yes`.
- For a large request, Claude suggests menu 3 instead.
- Each change is recorded as IMP1, IMP2 and so on in `improvements.md`, and under
  `## Improvements` in the other report files that exist.

## Project notes, CLAUDE.md and linked projects (menu 9)

**CLAUDE.md.** If a project has no `CLAUDE.md`, the agent asks at the start whether Claude
should write one (you approve the file) or carry on without it. If you choose to carry on, it
remembers that and does not ask again.

**Learned notes.** The agent keeps notes about each project in `workspace/<project>/knowledge/`,
outside the project. It updates them after implementation, review fixes and improvements, so later
tickets need fewer tokens. Notes are treated as hints: files changed since the last check are
listed, and Claude rereads that code. Secrets, personal data and ticket text are never written
there.

**Linked projects.** Before the stages, the agent asks for other project folders this change
may affect, for example the backend that a frontend calls. These are read-only. Claude reports
what could break in `## Impact on other projects` and lists follow-up work, but never edits
them.

## Existing conditions

Before new code is written, the conditions already in the code are checked: `if` and `switch`
logic, validations, permission checks, feature flags, show and hide rules and query filters.

| Stage | What happens |
|---|---|
| Dependency check | Lists the conditions with an ID (C1, C2 ...), file and line |
| Impact check | Marks each CHANGE, REMOVE, ADD or KEEP, with test checks |
| Implementation | Unless you already said what to do with a condition, shows the old and new code and waits for `approve C1` |
| Unit tests | Tests changed conditions both ways, and the unchanged ones nearby |
| Code review | Flags a condition change with no recorded approval or instruction as High |

These rules are instructions to Claude, not hard blocks. Read each permission prompt too.

## Approvals

| Action | Approval |
|---|---|
| Reading and searching files, `git status`/`diff`/`log`, version checks, PHP syntax check, web search, Figma reads, shared skills | not needed |
| Saving the report files in the current ticket folder | not needed |
| The project's test and build commands (below) | not needed |
| Changing project code, other file changes, deletes, installs, other commands | asked |
| Reading `.env` files, `git commit`, `git push`, database migrations | blocked |

The test and build commands that run without asking are:

- **Frontend:** `package.json` scripts whose names start with `test` or `build`, plus `ng test` and `ng build`.
- **Backend:** `vendor/bin/phpunit` or `bin/phpunit`, `composer test` scripts and Symfony
  `lint:` commands.

A script that mentions deploy, publish, release, upload, push, install, migration or docker
still asks.

Tests and builds run your project's code, so they can change files, and backend tests can
change the database they connect to. Read test and script changes before you approve them.

Newer Claude Code versions may ask about each extra folder the agent adds (the shared folder
and the ticket folder). The cursor starts on `No, exit`, so press the down arrow to choose `Yes, add it`, then Enter.

## Time and tokens

The result screen shows the start and finish times, the time taken and the tokens used. Claude Code sends
the token numbers to a small receiver that listens on your machine only (127.0.0.1) and
needs Node.js. They are kept in `workspace/<project>/<ticket>-usage.log`. If you already use
Claude Code telemetry, your settings are left alone.

## Shared skills for every project

Keep them in `ticket-agent/.claude`:

    ticket-agent/.claude/skills/<skill-name>/SKILL.md

The agent also uses `commands`, `agents`, `rules` and `CLAUDE.md` from that folder. It ignores
settings files, hooks, permissions and secret files. A skill with
`disable-model-invocation: true` is not used automatically. To import skills from another
folder, run `bash ticket-agent/ticket-flow.sh skills "path/to/.claude"`. The `shared/` folder holds a generated copy, so do not edit it.

## Where files go

    ticket-agent/workspace/
      my-frontend/
        knowledge/         learned notes (see menu 9)
        ABC-123/           ticket.md dependency.md impact.md plan.md tests.md
                           coverage.md coverage-html/ review.md
        ABC-123_v2/        made when the ticket changes after it was implemented

`workspace/`, `shared/` and `.runtime/` are made on each machine and are in `.gitignore`.
Read the reports and approve the changes yourself. The agent never commits or pushes.

To change the impact report layout, create `ticket-agent/templates/impact-report.md`.

## Share it

    bash ticket-agent/ticket-flow.sh share

Makes a zip (or tar.gz) without your tickets, reports or `agent.env`.

## Platform notes

- **macOS:** the built-in bash 3.2 is too old. After `brew install bash`, the script restarts
  itself with Homebrew's bash. `timeout` is optional (`brew install coreutils`).
- **Windows:** paths are shown as `C:/...`. The coverage report opens in your default browser.
- **Linux:** a coverage report opens with `xdg-open` or Chrome.

## Author and license

Created by **Mihir Bagade**. Released under the [MIT License](LICENSE).
