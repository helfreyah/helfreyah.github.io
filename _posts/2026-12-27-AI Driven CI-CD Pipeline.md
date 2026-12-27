
Lately I have been thinking about an agentic AI security step in the CI/CD pipeline, so I built a small lab with GitHub to see the results.

The main idea is simple: when a developer opens a pull request that contains vulnerable code, the AI reports it and can suggest a fix. If a person approves the fix, it is opened as a new pull request. This saves us time in the CI/CD pipeline.

There is also a loop: the fix pull request goes through the same checks. Code analysis tools run on it, and the AI reviews the code again.

Let's see the results.

## Dashboard

I developed an app called **HelfReview** with Claude to follow pull requests, commits and vulnerabilities. As you can see below, it has a dashboard.

![[Pasted image 20261226224724.png]]


## AI Models

![[Pasted image 20261226223947.png]]

There is a settings panel for the AI models, where you add your own API keys. I chose Claude and Gemini for this demo, but you can choose what you want (Claude, OpenAI, Gemini and so on).

## Pull Request Review

I opened a pull request on GitHub. **HelfReview** analyzed the code and posted a summary of the results.

![[Pasted image 20261226224849.png]]

It also leaves a comment with a remediation on the vulnerable line.

![[Pasted image 20261226224948.png]]

The same results are available inside **HelfReview**.

![[Pasted image 20261226225145.png]]

The AI models vote on whether each finding is real or a false positive. You can see the votes above.

We can also suppress a finding, either from the dashboard or with a comment on the pull request.

![[Pasted image 20261226225234.png]]

This saves time for both developers and the security team. If an incident happens, you can also check the audit log and see who decided what.

## Suggested Fixes

The AI can suggest code fixes. For example:

![[Pasted image 20261226225517.png]]

AI can write vulnerable code too, so we cannot trust it easily. That is why another AI model reviews the fix to reduce the risk. In my opinion, at the end of the day the security team must still analyze the code.

If you approve the fix, you can open it as a new pull request.

![[Pasted image 20261226225626.png]]

![[Pasted image 20261226225742.png]]

## Findings

The Findings page lists every security issue across all repositories, with its severity, file and line, OWASP category, pull request and AI verdict.

![[Pasted image 20261226230122.png]]

## Model Votes

When the models find a risk, they vote on it. Below you can see each model's comment explaining why it is a true positive or a false positive.

![[Pasted image 20261226230350.png]]

In this example the finding is real. One model called it a false positive, but because the models disagreed, it was kept as **Disputed** instead of being dropped.

## Suppressions

The Suppressions page lists the code that HelfReview no longer reports. Each entry shows the finding, the repository and file, the suppressed line, the scope, the reason and note, who suppressed it and when it expires. A suppression stays in place when lines move and ends when the code changes. Selecting **Remove** brings the finding back.

I suppressed the finding above only to demonstrate the feature.

![[Pasted image 20261226230528.png]]

## Integrations

The Integrations page connects HelfReview to GitHub, GitLab and Bitbucket Cloud using access tokens, which are stored encrypted. Each card shows the connection status and the permissions the token needs. No webhooks or public address are required. The page also lists the pull request commands: `/fp` marks a false positive, `/suppress` accepts a risk, optionally for a limited time, and `/reopen` removes a suppression.

![[Pasted image 20261226230957.png]]

## Repositories

The Repositories page lists the repositories whose pull requests HelfReview reviews. Each row shows the platform, whether review is automatic, and the merge gate level. **Advisory** means findings are reported but merging is not blocked. You can add a repository, change its policy under **Settings** or remove it.

![[Pasted image 20261226231047.png]]

## Final

AI-driven tools do not replace a security engineer's review, tests or scanners. AI can miss problems and can be wrong. Your code is also sent to the model providers you choose, so check their data terms before using it.

Think of it as a reviewer that is always available, reads every change, and leaves the final decision to you.

I will publish this project on GitHub, but first I have to make some improvements and test the AI consensus. That is actually the most important part.
