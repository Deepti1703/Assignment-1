### Logic Log: Handling GitHub API Rate Limits

When building this Lead Sniper workflow, the biggest issue I ran into was GitHub's API rate limits. By default, GitHub only lets you make 60 requests per hour if you aren't authenticated, which is way too low if a repo gets a lot of stars quickly. 

Here is how I solved the rate limiting and tracking issues:

- **Using a Personal Access Token (PAT):**
Instead of sending anonymous requests, I attached my GitHub API key to the header in the HTTP nodes. Doing this automatically bumps the rate limit up to 5,000 requests an hour, which is more than enough for polling most repos unless they go completely viral on HackerNews or something.

- **Smart Deduplication to Save API Calls:**
Since I'm using a Schedule node to check for new stargazers every 15 minutes, I needed a way to avoid re-fetching users I already processed. I wrote a small JavaScript snippet in the Code node that saves the `starred_at` timestamp of the newest star directly into n8n's workflow static data. Every time the workflow runs, it filters out anyone who starred before that saved timestamp. This means I only ever request the full user profile info for *brand new* stars. It saves a massive amount of API calls compared to fetching the same list every single time.

- **Filtering Before AI:**
I also made sure to put the IF condition (checking for >100 followers or >50 repos) right after getting the user profiles but *before* the OpenAI node or the Database node. This cuts off the flow early for normal users and prevents wasting ChatGPT tokens on low-value leads, saving money and reducing rate limits on the OpenAI side as well.
