git log --author="<your git email>" --since="<joining date>" --no-merges --pretty="%h|%ad|%s" --date=short > my_commits.txt
git log --author="<your git email>" --since="<joining date>" --no-merges --name-only --pretty=format: | sort | uniq -c | sort -rn | head -50 > my_top_files.txt






Input: jira_export.csv (tickets assigned to me). Do not invent anything; write "unknown" where data is missing.
1. Drop tickets resolved as Won't Do, Duplicate or Cannot Reproduce.
2. Group the rest into 5-8 themes using Epic, Component, Labels and Summary.
3. Per theme: name, date range, ticket count, total story points, issue-type mix, the business problem in 2 lines, what was delivered in 3-5 bullets, and the 3 most substantial ticket keys.
4. List tickets that fit no theme.
Write the result to themes.md.




Using my_commits.txt and my_top_files.txt (my commits only):
1. Read the diffs of my commits (git show <hash>), not the whole codebase.
2. Match commits to themes in themes.md by the Jira key in the commit message. Describe what I changed: endpoints, services, consumers, scheduled jobs, DB changes, tests, pipeline and config.
3. Build two tech lists with versions:
   (a) "Wrote code in": anything that appears in my diffs.
   (b) "Present in service": found in pom.xml/build.gradle, package.json, Dockerfile, pipeline or deployment files, but not in my diffs.
4. Count commits, files touched and tests added per theme.
5. Mark anything you inferred rather than read.
Append to themes.md under each theme.




Using themes.md, interview me one question at a time on what the files can't show: my role per theme (owned / shared / assisted), scale (volumes, users, job counts, run times), before/after outcome, production incidents, review feedback.
Then write evidence.md with one record per theme:
  Theme | Period | Problem | What I did | My role | Wrote code in | Present in service | Scale/metric and its source | Proof (tickets, points, commits) | Tags (backend, frontend, testing, devops, ai-assisted) | Can I explain this for 5 minutes? (yes / needs revision)
Then write evidence_sanitized.md: replace client, application, team and system names with generic descriptions; remove ticket keys, repo names, hostnames, URLs, people's names and any figure I mark confidential. List every substitution so I can check it.