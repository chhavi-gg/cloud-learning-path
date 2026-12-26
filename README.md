# Where do I start with the cloud?

![Ten builds, from a budget alert to hosting an agent](docs/cover.jpg)

This is a path from "what even is the cloud?" to "I put a working app online, and I know what it costs". It tells you what to learn, in what order, what to build and which jobs use it.

## Start here

| You are | Your first three steps |
| --- | --- |
| **A student** | 1. Read [what it is](#what-is-it)<br>2. Try [Ten AWS Projects](https://github.com/chhavi-gg/ten-aws-projects) on your own computer, no account needed<br>3. Do steps 0 and 1 of the [roadmap](#the-roadmap) |
| **Working in tech** | 1. Pick the cloud your team uses<br>2. Look up what you already know in the [Cloud Service Finder](https://chhavi-gg.github.io/cloud-service-finder/)<br>3. Start the [roadmap](#the-roadmap) at step 2 |
| **Not technical** | 1. Read [what it is](#what-is-it)<br>2. Type a need, such as "where do I put photos", into the [Cloud Service Finder](https://chhavi-gg.github.io/cloud-service-finder/)<br>3. Look at the [beginner exams](https://github.com/chhavi-gg/cloud-ai-certifications), which need no code |

**On this page:** [What is it?](#what-is-it) · [Why care?](#why-should-i-care) · [Roadmap](#the-roadmap) · [See it](#what-does-it-look-like) · [Project ideas](#what-can-i-build) · [Jobs](#which-jobs-use-this) · [What next](#what-next)

## What is it?

The cloud is **renting someone else's computers** and usually paying for what you use, like electricity.

Say you open an online shop. Without the cloud, you buy a server that's big enough for your busiest day, and it sits idle the rest of the year. With the cloud, you use a little on quiet days and more during a sale.

Most of it comes down to four things you rent: a place for **files**, a place for **data**, something that **runs your code**, and rules about **who may do what**.

## Why should I care?

- **It's huge and still growing.** Companies spent [$167.7 billion on cloud infrastructure](https://techinsights.com/blog/global-cloud-market-q3-2026-growth) in July to September 2026, up 55% in a year.
- **Three companies lead it.** [Amazon has 26%, Microsoft 19% and Google 16%](https://datacenterknowledge.com/cloud/cloud-revenue-hits-168b-as-ai-capacity-expands). (Synergy Research Group, third quarter of 2026)
- **India is growing fast too.** Spending on public cloud there was forecast to grow [28.1% to $17.5 billion](https://www.business-standard.com/industry/news/india-public-cloud-spending-gartner-ai-infrastructure-2026-126060200602_1.html) in 2026. (Gartner)

**The other side:** it's easy to run up a bill by leaving something switched on. That's why the first step is a budget alert.

## Which cloud should I pick?

**Pick one** and finish it before you try another. Which one? The one used by the job, team or course you care about. No reason yet? Any of them is fine, because the steps are the same on all three and what you learn carries over.

| | Try it without an account |
| --- | --- |
| **AWS** | [Ten AWS Projects](https://github.com/chhavi-gg/ten-aws-projects) |
| **Microsoft Azure** | [Ten Azure Projects](https://github.com/chhavi-gg/ten-azure-projects) |
| **Google Cloud** | [Ten Google Cloud Projects](https://github.com/chhavi-gg/ten-google-cloud-projects) |

## The roadmap

Ten small builds, about six weeks at three hours a week. The times are estimates. Each step links to the official guide for your cloud.

| Step | You learn to | Time | Cost to watch |
| --- | --- | --- | --- |
| 0 | Set a budget alert | 30 minutes | None |
| 1 | Put a web page online | 1 hour | Very small |
| 2 | Run a function | 2 hours | Very small |
| 3 | Save data | 2 hours | Delete the database after |
| 4 | Give the least access | 2 hours | None |
| 5 | Hide a secret | 1 hour | Some charge per secret |
| 6 | Notice when it breaks | 2 hours | Very small |
| 7 | Call an AI model | 2 hours | Pay per question |
| 8 | Host an agent | An evening | Pay per use, delete after |
| 9 | Delete everything | 30 minutes | None |

New accounts often get free use for a while. Read what ends it, because the rules differ and they change: [AWS](https://aws.amazon.com/free/), [Azure](https://azure.microsoft.com/en-us/pricing/free-services), [Google Cloud](https://cloud.google.com/free).

### 0. Set a budget alert

Do this before anything else. An alert tells you about spending. It does not stop it.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) | [Budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) | [Budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets) |

- [ ] **Done when:** You have received a test or real alert email, or can see the budget on the billing page

### 1. Put a web page online

Upload one HTML page to file storage and open it on your phone.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html) | [Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website) | [Cloud Storage](https://docs.cloud.google.com/storage/docs/hosting-static-website) |

- [ ] **Done when:** A friend can open the link

### 2. Run a function

A few lines of code that wake up when someone calls them. No server to look after.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) | [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python) | [Cloud Run functions](https://docs.cloud.google.com/run/docs/quickstarts/functions/deploy-functions-gcloud) |

- [ ] **Done when:** It answers a request, and you know where to read its logs

### 3. Save data

Let the function count its visits in a small database.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) | [Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/quickstart-python) | [Firestore](https://docs.cloud.google.com/firestore/native/docs/create-database-server-client-library) |

- [ ] **Done when:** The number survives a new deploy

### 4. Give the least access

Your function should read its own table and nothing else.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | [Role-based access](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices) | [IAM](https://docs.cloud.google.com/iam/docs/using-iam-securely) |

- [ ] **Done when:** You removed a permission, saw it fail, and understood the error

### 5. Hide a secret

Move an API key out of your code.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) | [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) | [Secret Manager](https://docs.cloud.google.com/secret-manager/docs/overview) |

- [ ] **Done when:** You can search all your code and not find the key

### 6. Notice when it breaks

Make an alarm for errors, then break your function on purpose.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) | [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) | [Cloud Monitoring](https://docs.cloud.google.com/monitoring/docs/monitoring-overview) |

- [ ] **Done when:** The alarm reached you before you went looking

### 7. Call an AI model

Send one question to a model from your function. Limit the length of the answer.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html) | [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code) | [Gemini platform](https://docs.cloud.google.com/gemini/platform/overview) |

- [ ] **Done when:** You know what one question costs

### 8. Host an agent

Give the model one tool, and let the cloud run the loop.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) | [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) | [Gemini platform](https://docs.cloud.google.com/gemini/platform/overview) |

- [ ] **Done when:** It used your tool, and you can see that in its logs

### 9. Delete everything

Remove what you built, then check the bill two days later.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Free Tier](https://aws.amazon.com/free/) | [Free services](https://azure.microsoft.com/en-us/pricing/free-services) | [Free programme](https://cloud.google.com/free) |

- [ ] **Done when:** The cost page shows zero for new days

### Avoid a surprise bill

- Use the free plan if your cloud offers one, and read what ends it.
- Turn on two-step sign-in for the main account today.
- Never put keys on GitHub. People run programs that look for them.
- Delete what you're not using. Databases, addresses and disks can cost money while doing nothing.

## What does it look like?

| Open this | What you'll see |
| --- | --- |
| [Cloud Service Finder](https://chhavi-gg.github.io/cloud-service-finder/) | 42 common jobs, and the service for each on all three clouds |
| [Ten AWS Projects](https://github.com/chhavi-gg/ten-aws-projects) | A picture of how each project works, before any code |
| [One App, Three Clouds](https://github.com/chhavi-gg/one-app-three-clouds) | How small the difference between the clouds can be |

## What can I build?

| Level | Ideas |
| --- | --- |
| **Easy** (a weekend) | Your CV as a web page. A link that shares a file for one hour. A form that saves its answers. |
| **Medium** (2 to 3 weeks) | A photo album that makes small copies by itself. A short-link service that counts clicks. A daily reminder by email. |
| **Advanced** (a month or more) | A help desk with AI answers, logins and an alarm. An order system that loses nothing when one part stops. The same app on two clouds, with a cost comparison. |

**A strong first portfolio project:** join steps 1 to 7. A page where someone types a question, a function that answers it, a database that keeps count, a hidden key and an alarm. Draw it, build it, write down what it costs, and put it on GitHub.

## Which jobs use this?

| Role | What the work is | Show this |
| --- | --- | --- |
| **Cloud engineer** | Builds and looks after what runs in the cloud | An app online, with a drawing and its monthly cost |
| **DevOps or platform engineer** | Makes releases automatic and systems reliable | A project that tests and publishes itself |
| **Solutions architect** | Chooses the right parts and explains why. Usually after some experience | Two designs for one problem, compared |
| **Backend developer** | Writes the code that runs there | An API with a database and tests |
| **Cloud security** | Controls who can reach what | A project where you removed access and explain why |
| **Cloud sales or project roles** | Explains the cloud to customers and plans the work. Little or no code | A beginner certificate and one clear write-up |

**Search for:** "cloud engineer", "junior DevOps", "cloud support", "site reliability", "solutions architect", for example on [LinkedIn Jobs](https://www.linkedin.com/jobs/). Cloud support is often a way in for beginners. Read ten adverts and learn what they repeat.

## What next?

**Free lessons:** [AWS Skill Builder](https://skillbuilder.aws/), [Microsoft Learn](https://learn.microsoft.com/en-us/training/), [Google Skills](https://www.skills.google/). Some content on them is paid.

**Certificates:** [which exam suits you, and what it costs](https://github.com/chhavi-gg/cloud-ai-certifications).

**People to learn with:** [AWS user groups](https://builder.aws.com/community/user-groups), [Microsoft Tech Community](https://techcommunity.microsoft.com/), [Google developer communities](https://developers.google.com/community).

**Build agents to run there:** [the AI path](https://github.com/chhavi-gg/agentic-ai-learning-path). **Build in 3D, AR and VR:** [the AR/VR path](https://github.com/chhavi-gg/xr-developer-roadmap).

Links and numbers checked on 26 December 2026.

[MIT licence](LICENSE)
