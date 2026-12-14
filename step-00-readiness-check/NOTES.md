# Step 00: Readiness check notes

## Tool versions (Windows, PowerShell, 13 Dec 2026)

| Tool | Version | OK? |
| --- | --- | --- |
| node | v24.9.0 | **Not yet**: needs 24.22.1 or later before Step 01 (install the current Node 24 LTS from nodejs.org) |
| npm | 11.19.0 | Yes |
| git | 2.46.0.windows.1 | Yes |
| cf (`npx cf --version`) | Not checked yet | Check after upgrading Node |

Clone: `C:\Users\shoai\Documents\GitHub\learn-mcp`, `origin` = my fork (shoaibmalick/learn-mcp), `upstream` = panaversity/learn-mcp.

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Pending: passes when this file is committed, tagged `step-00-done` and pushed in GitHub Desktop | — |
| 2. The terminal | Yes. Each PowerShell window has its own environment, so a variable set in one window is gone in a new one | — |
| 3. Reading TypeScript | Mostly: questions 1 and 3 right. On question 2 I explained that `await` frees the thread, but the main point is that `fetch` returns a promise and `await` waits for the response before the next line uses it | To read: 14.8 "What does await do?" |
| 4. HTTP, JSON and APIs | Partly: saw `HTTP/1.1 200 OK`; still to read `content-type`, `default_branch` and say what a missing repo returns | — |
| 5. SQL basics | Yes (one row: Karachi Foods, 500) | — |
| 6. Keeping secrets safe | Not yet. I said `.env` and `os.environ`; the Worker reads `.dev.vars` locally and a secret set with `cf workers secrets update NEON_URL` in production. After a leak, rotate the key **first**, because deleting the commit isn't enough on a public fork | To read: 14.7, 17.8, field guide F0, F1, F6 |
| 7. Working with Claude in a Claude project | Mostly: project with my local folder and a never-commit rule. Still to do: add my GitHub fork to the project and try the `build-mcp-server` skill | — |

## Open items before Step 01

- [ ] Upgrade Node to 24.22.1 or later, then check `npx cf --version`
- [ ] Finish check 4 (content-type, default_branch, missing repo)
- [ ] Read the lessons for checks 3 and 6, then retake them
- [ ] Add my GitHub fork to the Claude project and try the `build-mcp-server` skill (check 7)

## Reflection (in my own words)

- What I learned: TODO (write this yourself)
Answer = I learnt about the fetch keyword that it returns a promise and not actual response. Await wait for the actual response. I also learn about the cloudflare worker that it a program which runs on the cloudflare server for us. When We run the deploy command, then cloudflare will give it a public URL so basically MCP server is a worker which will return result once we call it. We will talk to it at address plus /mcp. We can't save secrets inside the code for security purpose so if worker is running on our local computer then we save the secrets from .dev.vars file. We also include this file in gitignore. One cloudflare, there is no .dev.vars file. We hand the values to Cloudflare once with cf workers secrets update NEON_URL. Cloudflare will store it in encrypted form and gives to the worker when needed.
 
- What was hard and how I got past it: TODO (write this yourself)
Answer = It was easy for me as most of the topics I already know. Some topics I am not sure which i understand now

- What I will learn next on my own: TODO (write this yourself)
Answer = I will explore more about cloudflare worker and how it act our MCP Server.
