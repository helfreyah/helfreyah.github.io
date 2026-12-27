---
layout: post
title:  AI-Driven CI/CD Pipeline
date: 2026-12-27
categories: [Application Security]
---

Lately I have been thinking about an agentic AI security step in the CI/CD pipeline, so I built a small lab with GitHub to see the results.

The main idea is simple: when a developer opens a pull request that contains vulnerable code, the AI reports it and can suggest a fix. If a person approves the fix, it is opened as a new pull request. This saves us time in the CI/CD pipeline.

There is also a loop: the fix pull request goes through the same checks. Code analysis tools run on it, and the AI reviews the code again.

Let's see the results.

## Dashboard

I developed an app called **HelfReview** with Claude to follow pull requests, commits and vulnerabilities. As you can see below, it has a dashboard.

![](/images/d1.png)


## AI Models

![](/images/d2.png)

There is a settings panel for the AI models, where you add your own API keys. I chose Claude and Gemini for this demo, but you can choose what you want (Claude, OpenAI, Gemini and so on).

## Pull Request Review

I opened a pull request on GitHub. **HelfReview** analyzed the code and posted a summary of the results.

![](/images/d3.png)

It also leaves a comment with a remediation on the vulnerable line.

![](/images/d4.png)

The same results are available inside **HelfReview**.

![](/images/d5.png)

The AI models vote on whether each finding is real or a false positive. You can see the votes above.

We can also suppress a finding, either from the dashboard or with a comment on the pull request.

![](/images/d6.png)

This saves time for both developers and the security team. If an incident happens, you can also check the audit log and see who decided what.

## Suggested Fixes

The AI can suggest code fixes. For example:

![](/images/d7.png)

AI can write vulnerable code too, so we cannot trust it easily. That is why another AI model reviews the fix to reduce the risk. In my opinion, at the end of the day the security team must still analyze the code.

If you approve the fix, you can open it as a new pull request.

![](/images/d8.png)

![](/images/d9.png)

## Findings

The Findings page lists every security issue across all repositories, with its severity, file and line, OWASP category, pull request and AI verdict.

![](/images/d10.png)

## Model Votes

When the models find a risk, they vote on it. Below you can see each model's comment explaining why it is a true positive or a false positive.

![](/images/d11.png)

In this example the finding is real. One model called it a false positive, but because the models disagreed, it was kept as **Disputed** instead of being dropped.

## Suppressions

The Suppressions page lists the code that HelfReview no longer reports. Each entry shows the finding, the repository and file, the suppressed line, the scope, the reason and note, who suppressed it and when it expires. A suppression stays in place when lines move and ends when the code changes. Selecting **Remove** brings the finding back.

I suppressed the finding above only to demonstrate the feature.

![](/images/d12.png)

## Integrations

The Integrations page connects HelfReview to GitHub, GitLab and Bitbucket Cloud using access tokens, which are stored encrypted. Each card shows the connection status and the permissions the token needs. No webhooks or public address are required. The page also lists the pull request commands: `/fp` marks a false positive, `/suppress` accepts a risk, optionally for a limited time, and `/reopen` removes a suppression.

![](/images/d13.png)

## Repositories

The Repositories page lists the repositories whose pull requests HelfReview reviews. Each row shows the platform, whether review is automatic, and the merge gate level. **Advisory** means findings are reported but merging is not blocked. You can add a repository, change its policy under **Settings** or remove it.

![](/images/d14.png)

## Final

AI-driven tools do not replace a security engineer's review, tests or scanners. AI can miss problems and can be wrong. Your code is also sent to the model providers you choose, so check their data terms before using it.

Think of it as a reviewer that is always available, reads every change, and leaves the final decision to you.

Project : [Github](https://github.com/thereyahc/HelfReview)


<style>
  img[src*="/images/"] {
    transition: transform .2s ease;
    cursor: zoom-in;
  }
  img[src*="/images/"]:hover {
    transform: scale(1.6);
    position: relative;
    z-index: 10;
    box-shadow: 0 10px 40px rgba(0, 0, 0, .5);
  }
</style>

