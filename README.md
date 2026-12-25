# Cloud Learning Path

![Ten steps climbing across AWS, Azure and Google Cloud](docs/cover.jpg)

Ten small builds that teach the cloud on AWS, Azure or Google Cloud. The steps are the same on all three, so what you learn on one carries over.

**Pick one cloud** and finish it before you try another. Which one? The one used by the job, team or course you care about. If you have no reason, any of them is fine.

Each step links to the official guide for your cloud and takes from half an hour to an evening.

## 0. Set a budget alert

Do this before anything else. An alert tells you about spending. It does not stop it.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) | [Budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) | [Budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets) |

- [ ] **Done when:** You have received a test or real alert email, or can see the budget on the billing page

## 1. Put a web page online

Upload one HTML page to file storage and open it on your phone.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html) | [Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website) | [Cloud Storage](https://docs.cloud.google.com/storage/docs/hosting-static-website) |

- [ ] **Done when:** A friend can open the link

## 2. Run a function

A few lines of code that wake up when someone calls them. No server to look after.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) | [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python) | [Cloud Run functions](https://docs.cloud.google.com/run/docs/quickstarts/functions/deploy-functions-gcloud) |

- [ ] **Done when:** It answers a request, and you know where to read its logs

## 3. Save data

Let the function count its visits in a small database.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) | [Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/quickstart-python) | [Firestore](https://docs.cloud.google.com/firestore/native/docs/create-database-server-client-library) |

- [ ] **Done when:** The number survives a new deploy

## 4. Give the least access

Your function should read its own table and nothing else.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | [Role-based access](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices) | [IAM](https://docs.cloud.google.com/iam/docs/using-iam-securely) |

- [ ] **Done when:** You removed a permission, saw it fail, and understood the error

## 5. Hide a secret

Move an API key out of your code.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) | [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) | [Secret Manager](https://docs.cloud.google.com/secret-manager/docs/overview) |

- [ ] **Done when:** You can search all your code and not find the key

## 6. Notice when it breaks

Make an alarm for errors, then break your function on purpose.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) | [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) | [Cloud Monitoring](https://docs.cloud.google.com/monitoring/docs/monitoring-overview) |

- [ ] **Done when:** The alarm reached you before you went looking

## 7. Call an AI model

Send one question to a model from your function. Limit the length of the answer.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html) | [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code) | [Gemini platform](https://docs.cloud.google.com/gemini/platform/overview) |

- [ ] **Done when:** You know what one question costs

## 8. Host an agent

Give the model one tool, and let the cloud run the loop.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) | [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) | [Gemini platform](https://docs.cloud.google.com/gemini/platform/overview) |

- [ ] **Done when:** It used your tool, and you can see that in its logs

## 9. Delete everything

Remove what you built, then check the bill two days later.

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| [Free Tier](https://aws.amazon.com/free/) | [Free services](https://azure.microsoft.com/en-us/pricing/free-services) | [Free programme](https://cloud.google.com/free) |

- [ ] **Done when:** The cost page shows zero for new days

## Your final project

Join steps 1 to 7: a page where someone types a question, a function that answers it, a database that keeps count, a hidden key and an alarm. Draw it, build it, write down what it costs, and put it on GitHub.

Need a start? [One App, Three Clouds](https://github.com/chhavi-gg/one-app-three-clouds) has a small API ready for all three.

## Avoid a surprise bill

- Use the free plan if your cloud offers one, and read what ends it.
- Turn on two-step sign-in for the main account today.
- Never put keys on GitHub. People run programs that look for them.
- Delete what you're not using. Databases, addresses and disks can cost money while doing nothing.

## Next

- Same service, another cloud: [Cloud Service Finder](https://chhavi-gg.github.io/cloud-service-finder/)
- Build agents: [Agentic AI Learning Path](https://github.com/chhavi-gg/agentic-ai-learning-path)
- Get certified: [Cloud AI Certifications](https://github.com/chhavi-gg/cloud-ai-certifications)

Links checked on 25 December 2026.

[MIT licence](LICENSE)
