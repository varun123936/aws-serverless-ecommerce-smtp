# Complete Video Learning Guide
## AWS Serverless E-Commerce Project ("Nova Shop") – Architecture, Terraform, CI/CD and Live Demo

> **Source:** Transcript of a ~1h28m live workshop session (multicloud DevOps batch). A trainer (Vira) introduces the session, student **Deepak** explains the architecture, the trainer adds deep-dive commentary, student **Manoj** demonstrates the deployment and testing, and the session ends with Q&A.

---

## How to read this document

To keep things honest, every block is tagged:

| Tag | Meaning |
|---|---|
| **[VIDEO]** | Explicitly said or shown in the session. |
| **[BACKGROUND]** | Extra knowledge I added so you can understand the concept from scratch. Not claimed by the speakers. |
| **[UNCLEAR]** | The transcript is garbled, contradictory or incomplete here, so I flag it instead of guessing. |
| **[ILLUSTRATIVE CODE]** | The video showed code on screen, but the transcript contains no code text. All code in this guide is written by me to teach the idea, not copied from the project. |

### Transcript quality notes (important)
The transcript is auto-generated speech-to-text from a mixed English/Hindi-accented session. Known problems:

1. Service names are often mis-transcribed: "Dynamob" = DynamoDB, "cloudatch" = CloudWatch, "Cognto" = Cognito, "WAR/W" = WAF, "SQL service" (in one place) = SQS, "cloud phone/cloud print" = CloudFront, "TFR" = `TF_VAR`, "event function" = EventBridge, "RDF proxy" = RDS Proxy, "S3 insert code" = S3 static site content.
2. **[UNCLEAR] Table/database layout.** Deepak says three DynamoDB tables (products, cart, orders). Manoj's demo says Dynamo shows only *cart* and *products* tables and that "orders" was moved to **MySQL on RDS** (with RDS Proxy). The sentence "we replaced the product part with MySQL" conflicts with "where is the orders table?". Most consistent reading: **orders live in RDS MySQL in the final deployed version**, while the architecture diagram shows the original design (orders in DynamoDB). Section 3 explains both.
3. **[UNCLEAR]** "Nine secrets" are mentioned, but only about eight are named (AWS access key ID, AWS secret access key, TF state bucket, alarm email, SMTP host, SMTP port, SMTP username, SMTP password). The ninth is not identifiable.
4. **[UNCLEAR]** Lambda count: Deepak says "four Lambdas" (products, cart, orders, order-processing). Manoj lists four in the console (catalog, cart, orders, notifier). The "order-processing" and "notifier" Lambdas may be the same or different roles; the transcript is ambiguous. I describe the roles and flag where the transcript is inconsistent.
5. **[UNCLEAR]** Some claims by the trainer are simplified or technically inaccurate (for example "10,000 default concurrency", "unlimited DynamoDB", DLQ definition). I keep what he said, then add a **[BACKGROUND] Correction** so you don't repeat a wrong fact in an interview.

---

# 1. Video Overview

### 1.1 What is this video about?
**[VIDEO]** A workshop showing a **fully serverless e-commerce web application on AWS**, built by two students (a final-year student and a fresher who, six months earlier, "didn't even know how to create an AWS account"). It covers:

- The **architecture** (explained by Deepak).
- Deep-dive commentary on why each design choice was made (trainer).
- A **live deployment** using **Terraform** (Infrastructure as Code) and **GitHub Actions** (CI/CD), followed by **live testing** with the audience (Manoj).
- A tour of the deployed resources in the AWS console, and Q&A.

### 1.2 Main objective
Build an application that is **secure, scalable, cost-optimized, reliable, and needs minimal server management** (Deepak's words in spirit).

### 1.3 Problem being solved
**[VIDEO]** The trainer's story: a client wanted to host **four or five products** as microservices, did **not** want to manage infrastructure or server hours, and had a **limited budget**. A Kubernetes cluster was rejected as "gives a bill of lakhs/thousands of dollars". Serverless matched the requirement; the solution ran for 3 months without issues and with very low cost.

Key lesson stated: **understand the client's requirement first, then pick the right option out of the many AWS/Azure/GCP offers.** Cost is a first-class design input.

### 1.4 Why this matters for a software developer
- Most modern backends run on cloud managed services; knowing how they fit together is a core skill.
- It teaches **trade-off thinking** (serverless vs containers vs VMs), which is exactly what architecture interviews test.
- It shows how to turn a project into a **portfolio piece** (the trainer's main career message: freshers need demonstrable, deployable projects).

### 1.5 What you will be able to do after studying this guide
- Draw and explain the architecture end to end.
- Explain every service: its purpose, why chosen, what the alternative would be.
- Explain the order flow (sync part vs async part) and failure handling (SQS, DLQ, CloudWatch, SNS).
- Explain how Terraform + GitHub Actions deploy it, including remote state and locking.
- Answer interview questions at a ~5-year-experience level.

### 1.6 Where this is used in real life
Online shops, ticketing, food ordering, SaaS back-office APIs, startup MVPs, event-driven integrations; anywhere traffic is spiky and the team is small.

### 1.7 High-level picture (one paragraph)
A browser loads the site from **S3 through CloudFront** (guarded by **WAF**). The user signs up/logs in with **Cognito** and receives a **JWT**. The front end calls **API Gateway** with that JWT. API Gateway routes to small **Lambda** functions (products, cart, orders). Data lives in **DynamoDB** (and, in the demo, **MySQL on RDS** via **RDS Proxy**). When an order is placed, the order Lambda publishes an event to **EventBridge**, which feeds **SQS** and a notifier Lambda, so slow work (processing, confirmation email) happens **asynchronously**. **CloudWatch** collects logs/metrics; **SNS** emails alarms. **Terraform** builds everything; **GitHub Actions** runs Terraform and deploys code.

---

# 2. Prerequisite Concepts

Each prerequisite: What → Why → Problem solved → Analogy → Example → Link to this project. All content here is **[BACKGROUND]** unless stated.

### 2.1 Cloud computing and AWS account/IAM
- **What:** Renting computing resources (servers, storage, databases) over the internet and paying for usage. **AWS** is one provider (Azure and GCP are others, the trainer mentions both).
- **IAM (Identity and Access Management):** The permission system. *Users/keys* prove who you are; *policies* say what you may do; *roles* are identities that services (e.g. Lambda) assume.
- **Why:** Without IAM anyone with access could do anything.
- **Analogy:** Office building. Keycard = identity, door permissions = policy, temporary visitor badge = role.
- **Link:** Manoj says authentication uses access key ID + secret key, authorization uses IAM permissions, and every Lambda has an IAM role ("without roles how will Lambda trigger?").

### 2.2 Serverless
- **What:** You write code/config; the provider runs, scales and patches the servers. "Serverless" does not mean no servers; it means *you* don't manage them.
- **Why:** Eliminates OS patching, capacity planning, idle cost.
- **Analogy:** Taking a taxi vs owning a car. You pay per ride, not for parking, insurance and maintenance.
- **Link:** Lambda, API Gateway, S3, DynamoDB, SQS, EventBridge, Cognito are all serverless services in this project.

### 2.3 Monolith vs microservices
- **Monolith:** One deployable application containing everything.
- **Microservices:** Several small independently deployable services (products, cart, orders).
- **Why microservices:** Isolation of failures, independent scaling and deployment.
- **Link:** **[VIDEO]** "Even if one service goes down, the remaining services keep running." Separate Lambdas + separate data stores.

### 2.4 Web APIs, HTTP methods, JSON
- **API:** A contract by which a program asks another program to do something.
- **HTTP methods:** `GET` read, `POST` create, `PUT` update/replace, `DELETE` remove.
- **JSON:** Text format for structured data.
```http
GET /products            -> list products
PUT /cart                -> add/update items in the cart
POST /orders             -> place an order
```
- **Link:** Manoj shows API Gateway resources `/products`, `/cart`, `/orders` with GET and PUT methods.

### 2.5 Authentication vs authorization; JWT
- **Authentication (AuthN):** Who are you? **Authorization (AuthZ):** What can you do?
- **JWT (JSON Web Token):** A signed token (header.payload.signature) carrying claims such as user id and expiry. The server verifies the signature instead of looking up a session.
- **Analogy:** A stamped concert wristband; the guard only checks the stamp.
- **Link:** Cognito issues the JWT after login; API Gateway validates it before calling Lambda. **[VIDEO]** "If authenticated it proceeds to the back end, otherwise access denied."

### 2.6 SQL vs NoSQL
- **SQL (relational):** Tables with fixed schema and joins (MySQL, Aurora).
- **NoSQL (key-value/document):** Flexible items looked up mainly by key (DynamoDB).
- **Link:** Products/cart in DynamoDB; orders (in the demo) in MySQL/RDS. See comparison in Section 7.

### 2.7 CDN, edge locations, caching, TTL, invalidation
- **CDN:** A global network of cache servers (edge locations) that serve content from the location closest to the user.
- **TTL (time to live):** How long the cached copy is considered fresh.
- **Invalidation:** Forcing the CDN to drop cached copies so new content is fetched.
- **Link:** CloudFront in front of S3; trainer proposes a Lambda to invalidate cache when new content lands in S3.

### 2.8 Asynchronous processing, queues, events
- **Synchronous:** Caller waits for the full result. **Asynchronous:** Caller hands off work and moves on.
- **Queue:** Buffer holding messages until a consumer processes them. **Event bus:** Router that delivers events to interested targets by rules.
- **Analogy:** Restaurant: the waiter hands the ticket to the kitchen (queue) instead of cooking at your table.
- **Link:** EventBridge + SQS decouple "place order" from "process order / send email".

### 2.9 Infrastructure as Code (IaC) and Terraform
- **IaC:** Describe infrastructure in files; a tool creates/updates it repeatably.
- **Terraform:** HashiCorp tool; you write `.tf` files; `terraform plan/apply` makes the real cloud match them.
- **State file:** Terraform's record of what it created. Must be stored safely (remote) and protected against two people applying at once (**locking**).
```hcl
resource "aws_s3_bucket" "frontend" {
  bucket = "nova-dev-frontend"
}
```
- **Link:** The entire stack (S3, Lambda, IAM, Cognito, API Gateway, CloudFront, WAF, VPC, SMTP params) is Terraform.

### 2.10 CI/CD and GitHub Actions
- **CI/CD:** Automatically build, test and deploy on code changes or manual trigger.
- **GitHub Actions:** GitHub's workflow runner defined in YAML; **secrets** hold sensitive values.
- **Link:** Two workflows are run from the *Actions* tab: one creates the state bucket, one deploys.

### 2.11 Observability (logs, metrics, alarms, notifications)
- **Logs:** Text records. **Metrics:** Numbers over time. **Alarm:** Rule firing when a metric crosses a threshold. **SNS:** Publishes notifications (email, SMS).
- **Link:** CloudWatch + SNS email subscription (Manoj confirms the subscription email live).

### 2.12 WAF and rate limiting
- **WAF (Web Application Firewall):** Filters web requests by rules (IP, patterns, rate).
- **Rate limit per IP:** Blocks an IP that sends too many requests in a window, a basic defence against abuse/DoS.
- **Link:** **[VIDEO]** Two WAF rules; one is a rate limit per IP.

### 2.13 Connection pooling and database proxies
- **Problem:** Opening/closing DB connections for each request burns CPU/RAM. Lambda can spawn thousands of short-lived instances, each opening connections, which can exhaust a relational DB.
- **Proxy/pool:** A middle layer keeps a warm set of connections and shares them.
- **Link:** RDS Proxy sits between Lambda and RDS in the demo.

### 2.14 Concurrency
- **What:** Number of requests handled in parallel. Lambda creates a separate execution environment for each simultaneous request.
- **Link:** The trainer's "async/concurrent, not sequential" explanation.

---

# 3. Complete Transcript Explanation (Chronological)

The session has six chapters (the transcript's own chapter markers). For each major concept I use this template (condensed where a point doesn't apply):

**What · Why introduced · Problem solved · How it works internally · Step by step · Business purpose · Where used · Example · Common mistakes · When to use / not use.**

---

## Chapter 1 (0:00–10:30): Introduction and motivation

### 3.1.1 The career message: freshers need a portfolio  *(~1:40–3:30)*
**[VIDEO]**
- Freshers are usually not hired directly as DevOps engineers; saying "I deployed this architecture" without proof is not believable.
- Build a **portfolio** you can **demonstrate**; resume lines alone are not enough. Attend walk-ins, gain experience; the trainer says this advice is not only for IT.

**Why it matters (business/interview view):** Interviewers hire evidence. A live URL, a GitHub repo and an architecture diagram you can explain convert a claim into proof.

**Common mistake:** Listing "AWS, Terraform" as skills with nothing to show.
**How to apply:** Deploy this project in your own account, document it (README, diagram), and be ready to explain *why* each service was chosen.

### 3.1.2 Cost-driven architecture and the client story  *(~4:00–5:30)*
**[VIDEO]** Real client: 4–5 microservice products; no infrastructure management; no server-hours; limited budget → serverless architecture, 3 months stable, very low cost. "If you know Kubernetes you simply deploy a cluster and the bill is huge; understanding the requirement is the most important part."

- **What:** *Requirement-driven design.* Choose services by requirement, not by what you know best.
- **Why:** Cloud has dozens of options per problem; the wrong one costs money or time.
- **Business purpose:** Control cost, reduce operational burden, deliver faster.
- **When not to use serverless:** The trainer himself says very heavy workloads (e.g. extreme user counts) may justify **Kubernetes** for cost optimization at scale (see 3.3.4).

### 3.1.3 Students implementing a 90% shared design  *(~5:40–6:30)*
**[VIDEO]** The trainer shared the architecture; students completed it and added an extra ~10% layer. This is used as motivation. No technical content.

### 3.1.4 Session logistics  *(~6:40–10:30)*
Introductions, audio checks. Presenters speak English with some Hindi allowed. Nothing technical.

---

## Chapter 2 (10:33–23:00): Architecture explanation by Deepak

### 3.2.1 Project goal
**[VIDEO]** "AWS serverless e-commerce application": secure, scalable, cost-optimized, reliable, minimal server management.

### 3.2.2 Front end layer: S3 + CloudFront + WAF  *(11:07–12:15)*

**Amazon S3**
- **What:** Object storage (files in "buckets").
- **Why used:** Host the built front-end files (HTML/JS/CSS); no web server needed.
- **How:** Upload the build output; set a bucket policy so only CloudFront may read it (the demo mentions *bucket policy* and *Origin Access Control*).
- **Business purpose:** Pay only for storage/requests; practically unlimited scale. Trainer: "unlimited storage, unlimited scalability, no servers."
- **Mistake:** Making the bucket public instead of restricting to CloudFront.
- **Not suitable for:** Server-side rendering/dynamic pages (needs compute).

**Amazon CloudFront**
- **What:** AWS CDN.
- **Why:** Low-latency delivery from global edge locations; **[VIDEO]** example of customers in different geographies.
- **How internally:** User request → nearest edge → if cached, return; else fetch from **origin** (S3), cache, return.
- **Business purpose:** Faster pages → better conversion; lower origin load.
- **Mistake:** Forgetting that cached files stay stale until TTL expiry or invalidation (see 3.5.2).

**AWS WAF**
- **What:** Web application firewall filtering unwanted requests "based on configuration".
- **Business purpose:** Protect from abusive traffic cheaply, before it reaches back-end.
- Detail shown in Chapter 5 (two rules, rate limit per IP).

### 3.2.3 Authentication: Amazon Cognito and JWT  *(12:15–13:20)*
- **What:** Managed user directory + sign-up/sign-in service.
- **Why:** Writing your own login (password hashing, email verification, token issuing, reset flows) is risky and time-consuming.
- **How, step by step (video):**
  1. New customer signs up (email + password).
  2. Cognito sends a verification code by email.
  3. After verification, login succeeds and Cognito returns a **JWT access token**.
  4. The front end sends the token with each protected API call.
  5. API Gateway checks it; valid → continue; invalid → denied.
- **Where user data is stored:** **[VIDEO]** In Cognito itself, **not** in DynamoDB (trainer clarifies later at 32:01; Manoj: "we don't have to use any databases for that").
- **Mistake:** Thinking you must store users in your own table.
- **When not to use:** Very custom identity needs or strict data residency constraints; then consider alternatives.

### 3.2.4 Back end: API Gateway  *(13:25–14:00)*
- **What:** Managed "front door" for APIs.
- **Why:** Central place for routing, auth, throttling, monitoring.
- **How:** Front end sends HTTP request → API Gateway matches path/method → invokes the right Lambda.
- **Analogy (from the video):** Reception desk between front end and back end.

### 3.2.5 AWS Lambda: the four functions  *(14:00–15:45)*
| Function | Purpose (video) |
|---|---|
| **Product** (shown as *catalog* in the console) | All product-related operations, e.g. product page loads product info |
| **Cart** | Add to cart / cart operations |
| **Order** | Handle order requests when customer places order |
| **Order processing** | Background processing after the order is placed (consumes from SQS) |

- **What Lambda is:** Run code in response to an event; no server to manage.
- **Why:** No OS install/maintenance; scales automatically; pay per execution time.
- **How internally [BACKGROUND]:** On first request AWS starts an execution environment (cold start), runs your handler, may keep it warm for later requests, and starts more environments for concurrent requests.
- **Mistakes:** Long-running jobs (> 15 min limit), heavy startup code, forgetting IAM permissions.
- **Not suitable:** Long-lived connections, continuous heavy compute.

### 3.2.6 Data layer: DynamoDB with three tables  *(15:40–17:45)*
- **What:** Fully managed NoSQL key-value/document database.
- **Why three tables [VIDEO]:** different parts of the application handle different kinds of information; easier to organize/maintain.
  - **Products table:** name, price, description… used by product Lambda.
  - **Cart table:** used by cart Lambda.
  - **Orders table:** used by order Lambda and the order-processing Lambda.
- **Benefit [VIDEO]:** AWS manages the infrastructure and scales with the workload.
- **Business purpose:** No DBA effort, no capacity planning (on-demand mode is the closest fit to this claim).
- **[UNCLEAR] Later change:** In Chapter 6 Manoj says orders moved to MySQL/RDS (see 3.6.3).

### 3.2.7 Asynchronous order processing: EventBridge + SQS  *(17:50–19:40)*
**The idea:** Do not make the customer wait while all background work happens.

Step by step as Deepak explains:
1. Customer places an order; **Order Lambda** handles the request.
2. Order Lambda **publishes an order event to Amazon EventBridge** (event bus: receives events and routes them to targets by rules).
3. EventBridge routes the event to **SQS** (a queue). The message waits there until processed.
4. **Order-processing Lambda** reads from SQS, processes, and writes to the database.
5. The Order Lambda never directly manages the background work.

- **Why introduced:** Decoupling and resilience: if processing is slow or fails, the customer's request still completes.
- **Business purpose:** Better customer experience, smoother handling of traffic spikes.
- **Mistake:** Putting every step into one long synchronous request.
- **When not to use:** When the caller needs the result immediately and the whole thing is trivial (e.g. a simple read).

### 3.2.8 Monitoring and alerting: CloudWatch + SNS  *(19:40–20:45)*
- **CloudWatch:** AWS monitoring/observability; collects **logs and metrics** (Lambda executions, errors).
- **SNS:** Notification service. **[VIDEO]** A CloudWatch alarm → SNS → administrator **email subscription**.
- **Why:** Without monitoring "we don't know whether the application is working correctly".

### 3.2.9 End-to-end customer journey (Rahul)  *(20:54–22:46)*
1. Rahul opens website → **CloudFront** delivers front end stored in **S3**.
2. Registers/logs in with **Cognito** → **JWT**.
3. Browses products → front end calls **API Gateway** → **Product Lambda** → product data.
4. Cart actions → **Cart Lambda** → cart table.
5. Places order → **Order Lambda** → **EventBridge** → **SQS** → **Order-processing Lambda** → database.
6. **CloudWatch** monitors; alarm → **SNS** emails the admin.

*(Deepak's transcript says "Amazon CloudFront sends the request to API gateway"; in the demo CloudFront does have a second origin for API Gateway, so this is consistent with Chapter 4.)*

---

## Chapter 3 (23:00–32:55): Trainer's deep dive and Q&A

### 3.3.1 "Completely serverless" benefits  *(24:14–25:00)*
**[VIDEO]** End-to-end serverless; "once integrated you can relax"; DynamoDB scales automatically with no predefined configuration; "microservices serverless architecture with cost optimization."
**[BACKGROUND] Correction:** DynamoDB scales extremely well, but "unlimited" is a simplification: there are account/table throughput quotas, hot-partition risks, and cost grows with usage.

### 3.3.2 Why Lambda and not EC2? And the 15-minute question  *(25:04–26:20)*
**[VIDEO]**
- EC2 would also work, but the goal is no OS management/patching.
- Common doubt: "Lambda has a 15-minute limit; how does it keep serving requests?"
- Answer: Lambda is **asynchronous and concurrent**. Each *request* has a 15-minute max, not the whole application. Thousands of requests run **in parallel**, and most finish in fractions of a second.

**How it really works [BACKGROUND]:** Each concurrent request gets its own execution environment. The 15 minutes is the maximum duration of a *single invocation*.

### 3.3.3 Concurrency and scale claims  *(26:20–28:50)*
**[VIDEO]** "Lambda by default supports 10,000 concurrent requests… can handle 1,000+ at a time"; splitting into Lambdas per service and even per HTTP method (get/put/post/delete) could handle "up to 1 million requests"; cost is based on **execution time**, not the number of Lambda functions created.
**[BACKGROUND] Corrections:**
- Default **account-level** concurrency is **1,000** per region (can be raised via quota request). Newer burst-scaling rules also limit how fast it scales.
- Splitting functions does not multiply the account limit by itself (all functions share the regional pool unless you use reserved concurrency), but it does give **isolation**: one noisy function can't starve others if you reserve capacity.
- The cost point is correct: you pay for invocations and duration (GB-seconds); idle functions cost nothing.

### 3.3.4 When to choose Kubernetes instead  *(26:29–27:01)*
**[VIDEO]** For a huge user base (the trainer says "billions"), a heavy project could favor Kubernetes for cost optimization; this architecture is "very good for moderate applications, moderate requirements."
**Takeaway:** Serverless is cheapest at low-to-moderate and spiky load; at very high steady load, reserved/containerized compute can be cheaper.

### 3.3.5 Front end serverless too; no load balancer or autoscaling  *(29:13–29:45)*
**[VIDEO]** S3 is scalable; no load balancer/auto scaling used anywhere because AWS manages these; serverless gives high availability and scalability.

### 3.3.6 Microservice isolation and database per service  *(30:06–31:30)*
**[VIDEO]**
- Three DBs/tables separate; if one service or DB is down, others keep working.
- Services communicate by backend logic you write; DB-to-DB communication isn't needed unless you have relations between tables.
**Concept: database-per-service.** Prevents one service's schema change or outage from breaking others. **Trade-off:** cross-service queries/joins become harder.

### 3.3.7 Why SQS (or Kafka)  *(30:31–31:01)*
**[VIDEO]** If a sudden spike (e.g. "1 million requests") hits and Lambda/back end cannot keep up, SQS holds pending requests in a queue to process "in next order". Kafka could be used as an alternative.
**[BACKGROUND]** Queue = shock absorber. Kafka offers replayable logs and higher complexity/cost; SQS is simpler and fully managed.

### 3.3.8 User data lives in Cognito  *(32:01–32:09)*
**[VIDEO]** A question was raised about "user details"; the answer is Cognito stores user info, not DynamoDB.

### 3.3.9 Multi-cloud note  *(32:18–32:45)*
**[VIDEO]** Same pattern exists in Azure and GCP; another student (Vidit) is expected to demonstrate on GCP; the trainer also mentions open-id connect (OIDC) for CI/CD security.

---

## Chapter 4 (32:55–51:20): Practical demonstration by Manoj

### 3.4.1 GitHub repository secrets  *(34:18–35:30)*
**[VIDEO]** Secrets shown in *Settings → Secrets and variables → Actions*:
- **AWS access key ID / secret access key**: authentication for the pipeline. IAM permissions provide authorization.
- **Alarm email**: admin email to receive spike/alarm notifications.
- **SMTP host (Gmail SMTP), SMTP port 587, SMTP username, SMTP password** (Gmail credentials).
- **TF state bucket**: name of the S3 bucket for Terraform state.

**Why:** Keep credentials out of source code.
**Common mistakes:** Committing keys to the repo; using a personal main-account password.
**[BACKGROUND] Better practice:** Use a Gmail *app password* (or a transactional email service such as Amazon SES) and prefer **OIDC** over long-lived access keys. Manoj says he used keys but OIDC is possible and "we have tested OIDC".

### 3.4.2 Step 1: create the Terraform state bucket  *(35:30–36:50)*
**[VIDEO]**
1. *Actions → run workflow* with a globally unique bucket name ("mono state bucket live").
2. After ~30–60 seconds the S3 bucket exists.
3. Update the `TF_STATE_BUCKET` secret with that name.

**Why a separate bootstrap step?** Terraform's state bucket must exist *before* Terraform can store state in it (chicken-and-egg problem).
**Why remote state:** Local state on someone's laptop is lost or conflicts; remote state is shared and durable.

### 3.4.3 Step 2: deploy workflow  *(36:50–39:10)*
**[VIDEO]**
- Run *Deploy* workflow. Stages seen: **initialize → validate → apply** ("these resources are going to be created").
- Environment block in the workflow: region `us-east-1`, alarm email, SMTP host/port/username etc. passed as Terraform variables (`TF_VAR_*`, transcript says "TFR").
- Credentials come from `secrets.AWS_ACCESS_KEY_ID` / `secrets.AWS_SECRET_ACCESS_KEY`.
- Deployment takes about 15–20 minutes (observed ~8–12 minutes before it finished at ~51:00).

**Meaning of the steps [BACKGROUND]:** `init` downloads providers and configures the backend; `validate` checks syntax; `plan` previews; `apply` creates.

### 3.4.4 SNS subscription confirmation  *(40:05–40:40)*
**[VIDEO]** AWS emails a "subscription confirmation"; clicking *Confirm subscription* activates alarm emails.
**Why:** Prevents someone from subscribing your email to alerts without consent. **Mistake:** forgetting to confirm; then alarms never arrive.

### 3.4.5 Terraform code tour  *(41:26–51:20)*
**[VIDEO]** Manoj walks through the `.tf` files. (Code text isn't in the transcript; see Section 5 for illustrative equivalents.)

| Topic | What was said |
|---|---|
| **S3** | Two buckets: **state bucket** (Terraform state) and **front-end bucket** (site files). A bucket policy is attached. |
| **Lambda** | Zip files created and attached to Lambdas: catalog, cart, orders, notifier. Lambda layers (zip) mentioned. |
| **IAM** | IAM roles + policies for each Lambda; "you can give admin permissions for an easier process" (but see best practice below). Orders get extra permissions. |
| **Cognito** | User pool using **email as username attribute**, email verification, password authentication; app client. |
| **API Gateway** | Resources/routes for each Lambda; **Cognito JWT authorizer** on routes; proxy integration. |
| **CloudFront** | **Origin Access Control** for S3; **two origins**: S3 front end and API Gateway. |
| **SMTP/SSM** | SMTP variables passed in; password retrieved from **parameter store** (shown later in notifier code, `boto3` + parameters). |
| **locals** | Project name + environment naming convention, e.g. `nova-dev`. |
| **Monitoring** | CloudWatch alarms (e.g. "greater than or equals to" thresholds). |
| **Backend/state** | S3 backend with **`use_lockfile = true`**: S3-native locking; **no DynamoDB lock table needed**. |
| **VPC** | VPC with CIDR range, DNS support + DNS hostnames enabled, **two private subnets**, route table + associations, **VPC endpoints for DynamoDB and S3**. |

**[BACKGROUND] Best-practice note:** "Give admin permissions for easier process" is fine for learning but violates **least privilege** in real projects.
**[BACKGROUND] Why `use_lockfile`:** Older Terraform needed a DynamoDB table for state locking; newer versions (1.10+) can lock using a lock file in S3 itself, one fewer resource.
**[BACKGROUND] Why VPC endpoints:** Let private resources (Lambda in the VPC) reach S3/DynamoDB over AWS's network without a NAT gateway (which costs money), consistent with the cost theme.

---

## Chapter 5 (51:22–1:08:40): Testing the application

### 3.5.1 Live test with the audience  *(51:22–54:55)*
**[VIDEO]**
1. Deployment finishes and outputs the **CloudFront URL** (no custom domain yet; Route 53 can be added).
2. Manoj opens the site, creates an account, receives a **verification code by email**, confirms, logs in.
3. Adds a "mechanical keyboard" to the cart, checks out; order confirmation email arrives ("thanks for shopping at Nova Shop… total 79.50").
4. The link is shared in chat; many students test; someone confirms it works.
5. The trainer notes you can also get **HTTPS/SSL certificates** to be more secure.

**Test flow:** sign-up → verify → login → browse → cart → checkout → async email. This exercises Cognito, API Gateway, Lambda, DynamoDB, EventBridge, SQS and SNS/SMTP in one flow.

### 3.5.2 Cache invalidation idea  *(55:23–57:20)*
**[VIDEO]** Front end changes often; CloudFront caches content with a **TTL** (3h, 6h, 1 day). Old content would be served until TTL expires. Proposed solution: **a Lambda triggered by new uploads to S3 that invalidates CloudFront cache** so all edge locations load new content without manual steps.
**Business purpose:** Offers/prices update instantly. **Mistake:** Setting a long TTL and forgetting invalidation in the pipeline. **Alternatives [BACKGROUND]:** pipeline step `aws cloudfront create-invalidation`, or versioned file names.

### 3.5.3 CloudFront distribution and origins  *(57:31–58:30)*
**[VIDEO]** Two origins: S3 front end and API Gateway.

### 3.5.4 WAF  *(58:42–1:00:05)*
**[VIDEO]** Web ACL attached to CloudFront; **two rules**; one is a **rate limit per IP** to stop someone trying to crash the server.

### 3.5.5 Notifier Lambda  *(1:00:13–1:02:15)*
**[VIDEO]**
- EventBridge is the trigger so whenever a product is purchased, the notifier runs.
- Uses `os` (environment variables) and `boto3`; fetches the SMTP password from **Parameter Store**; builds the email (subject: order confirmation, from-address, to-address, message); sends via SMTP host/port.
- **[VIDEO]** "This is in the notifier Lambda only, not in others."

### 3.5.6 Cognito users view  *(1:02:19–1:04:30)*
**[VIDEO]** Users list shows **confirmed** and **unconfirmed** users; unconfirmed users can't proceed until verification; groups could be added later; authentication methods are configurable.

### 3.5.7 API Gateway inspection  *(1:04:58–1:06:40)*
**[VIDEO]** API (e.g. "nova-dev API") with resources `/cart`, `/products`, `/orders`; `GET` to read details, `PUT` for updates/purchases; routes use the **Cognito authorizer**; trainer reminds that GET/PUT could be split into separate Lambdas for scale.

### 3.5.8 Lambda triggers  *(1:06:40–1:08:30)*
**[VIDEO]** Lambda functions are **event-triggered**:
- All business Lambdas have **API Gateway** triggers.
- **Orders** also has an **SQS** trigger (queueing for heavy spikes).
- **Notifier** has the **EventBridge** trigger.
- Layers (zip) attached.
**[UNCLEAR]** This shows the order-related queue consumer is attached to the *orders* function, which differs slightly from Deepak's separate "order processing Lambda"; the exact split is not clear in the transcript.

---

## Chapter 6 (1:08:47–1:28:20): Monitoring and Q&A

### 3.6.1 CloudWatch logs  *(1:08:47–1:12:00)*
**[VIDEO]** Log groups per Lambda (cart, catalog, notifier, orders, proxy). In notifier logs you can see START → request ID → "confirmation mail sent to …" → END → REPORT, repeating per invocation, and the many students' purchases. If something goes wrong, read the log stream.

### 3.6.2 RDS Proxy  *(1:11:59–1:13:40)*
**[VIDEO]** A log group for **proxy** exists because the project uses **RDS Proxy** between back end and DB. Reason: without it each request opens a DB connection, uses it and closes it; repeated open/close burns RAM and CPU. The proxy **manages a connection pool**, validates credentials once, and lets Lambdas reuse connections.

### 3.6.3 DynamoDB vs RDS in the final deployment  *(1:13:42–1:15:00)*
**[VIDEO]** "A little bit of change in our architecture." DynamoDB shows **dev cart** and **dev products** tables; no orders table, because that part was replaced with **MySQL (RDS)**; "you can also use Aurora"; connect with **MySQL Workbench** to verify data; RDS does "two things".
**[UNCLEAR]** What exactly the "two things" are, and whether products also moved. Treat as: orders in MySQL, cart/products in DynamoDB.

### 3.6.4 Wrap-up and motivation  *(1:15:15–1:18:00)*
**[VIDEO]** Manoj notes they also tested OIDC and SES. The trainer expresses disappointment at poor mock-interview attendance, praises the team, and says such sessions will run monthly (two Sundays).

### 3.6.5 Deepak's architecture diagram with DLQ  *(1:18:05–1:19:00)*
**[VIDEO]** Shows flow: requests → Cognito → API Gateway → Lambda → CloudFront etc.; "complete async processing"; a **dead-letter queue (DLQ)** stores messages that could not be pulled/processed ("because back end is busy" in the trainer's wording) so failed requests can be inspected.

### 3.6.6 Q&A: order of creation  *(1:20:56–1:22:15)*
- Q: How do I decide the sequence of Terraform/repo creation?
- **[VIDEO]** A: First create **infrastructure** (Terraform), then use **CI/CD to deploy the application**. Terraform creates S3 buckets, Lambda functions, Cognito, everything; **code upload** for the front end is done with **GitHub Actions** (S3 content); Lambda code can also be uploaded by Terraform.

### 3.6.7 Documents and confidentiality  *(1:22:21–1:23:20)*
**[VIDEO]** The trainer will share a project document (LLD/HLD) to help explain the project in interviews; asks students **not** to share repos/documents publicly or sell them.

### 3.6.8 Q&A: Dead-letter queue and load testing  *(1:23:35–1:26:14)*
**[VIDEO]**
- Load tools (LoadRunner, JMeter) can be used; **test in a dev/test environment first**, add load to the Lambdas, don't deploy straight to production.
- DLQ: example "200 users, 150 succeed, 50 fail → the failed 50 land in the dead-letter queue"; "not an outage; some requests failed to process".
**[BACKGROUND] Correct definition:** A DLQ receives a message after it has been received and failed processing **N times** (the queue's `maxReceiveCount`). It's a diagnostic and recovery tool, not a "busy backend" overflow. Busy back ends mostly result in messages waiting in the main queue.

---

# 4. Architecture and Internal Working

## 4.1 Components and responsibilities

| Component | Responsibility | Talks to |
|---|---|---|
| Browser / front end | UI, calls APIs with JWT | CloudFront, Cognito, API Gateway |
| CloudFront | Global delivery + caching, two origins | S3, API Gateway |
| WAF | Filters bad traffic, rate limit per IP | Attached to CloudFront |
| S3 (front end) | Hosts static files | CloudFront (OAC) |
| S3 (state) | Terraform remote state + lock file | Terraform |
| Cognito | Users, sign-up, verification, JWT | Browser, API Gateway |
| API Gateway | Routing, JWT authorizer | Lambdas |
| Product/Catalog Lambda | Read products | DynamoDB (products) |
| Cart Lambda | Cart operations | DynamoDB (cart) |
| Order Lambda | Accept order, publish event | DB, EventBridge |
| Order-processing / SQS consumer | Process queued orders | SQS, DB |
| Notifier Lambda | Send confirmation email via SMTP | EventBridge, SSM, Gmail SMTP |
| EventBridge | Routes events | Notifier, SQS |
| SQS (+ DLQ) | Buffer + failure parking | Lambdas |
| DynamoDB | Products, cart (and orders in original design) | Lambdas |
| RDS MySQL + RDS Proxy | Orders in final demo (see unclear note) | Lambdas |
| CloudWatch + SNS | Logs, metrics, alarms, email alerts | All |
| Terraform + GitHub Actions | Builds & deploys | AWS |

## 4.2 Overall architecture

```mermaid
flowchart LR
  U[Customer Browser] --> WAF[AWS WAF]
  WAF --> CF[CloudFront CDN]
  CF -->|static files| S3[(S3 Front-end bucket)]
  CF -->|/api| APIGW[API Gateway]
  U -.sign up / login.-> COG[Cognito User Pool]
  COG -.JWT.-> U
  APIGW -->|validate JWT| COG
  APIGW --> LP[Product Lambda]
  APIGW --> LC[Cart Lambda]
  APIGW --> LO[Order Lambda]
  LP --> DP[(DynamoDB Products)]
  LC --> DC[(DynamoDB Cart)]
  LO --> RDSP[RDS Proxy] --> RDS[(RDS MySQL Orders)]
  LO -->|publish order event| EB[EventBridge]
  EB --> SQS[[SQS Queue]]
  EB --> LN[Notifier Lambda]
  SQS --> LOP[Order processing consumer]
  SQS -.failed after retries.-> DLQ[[Dead Letter Queue]]
  LN -->|SMTP| MAIL[Gmail SMTP]
  LP & LC & LO & LN --> CW[CloudWatch Logs/Metrics]
  CW -->|alarm| SNS[SNS Topic] --> ADMIN[Admin email]
```
**In simple English:** Everything the user sees is cached and delivered by CloudFront. Identity is handled by Cognito. API calls go through API Gateway, which only lets valid JWTs through. Small Lambdas read/write data. Placing an order creates an *event* so that heavy or slow work runs in the background. Everything writes logs to CloudWatch, and alarms email the admin through SNS.

## 4.3 Order placement: request and response flow

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API Gateway
  participant C as Cognito
  participant O as Order Lambda
  participant E as EventBridge
  participant Q as SQS
  participant P as Order Processor
  participant D as Database
  participant N as Notifier Lambda
  B->>A: POST /orders + JWT
  A->>C: Validate token
  C-->>A: Valid
  A->>O: Invoke
  O->>D: Save order (pending)
  O->>E: Publish OrderPlaced event
  O-->>A: 200 OK (order received)
  A-->>B: Order accepted
  E->>Q: Route event
  E->>N: Trigger notifier
  N-->>B: Confirmation email (SMTP)
  Q->>P: Deliver message
  P->>D: Update/process order
```
**Explanation:** The customer gets an immediate response once the order is received; processing and email happen afterward. If the processor fails, SQS retries the message and eventually moves it to the DLQ.

## 4.4 Data flow, error handling and storage

- **Storage:** user identities → Cognito; products/cart → DynamoDB; orders → DynamoDB (design) or RDS MySQL (demo); static files → S3; logs → CloudWatch; Terraform state → S3.
- **Retrieval:** Lambda uses AWS SDK (DynamoDB) or SQL (RDS via Proxy).
- **Errors:**
  - Invalid/missing JWT → API Gateway returns 401/403 before any Lambda runs.
  - Lambda failure → logged to CloudWatch; alarm → SNS email.
  - Queue message failure → retried, then DLQ (so no order is silently lost).
  - Abusive client → WAF rate limit blocks.
  - Spike → SQS buffers.

## 4.5 Deployment (CI/CD) flow

```mermaid
flowchart TD
  A[Developer pushes / triggers workflow] --> B[Workflow 1: Create state bucket]
  B --> C[Save bucket name as TF_STATE_BUCKET secret]
  C --> D[Workflow 2: Deploy]
  D --> E[terraform init with S3 backend + use_lockfile]
  E --> F[terraform validate]
  F --> G[terraform plan / apply]
  G --> H[Creates S3, Lambda, IAM, Cognito, API GW, CloudFront, WAF, VPC, SQS, EventBridge, RDS, CloudWatch, SNS]
  G --> I[Upload front-end build to S3]
  I --> J[Output: CloudFront URL]
```
**Explanation:** The two-step pattern exists because the state bucket must exist first. After that, one workflow builds everything and outputs the website URL.

---

# 5. Practical Code Walkthrough

> **[ILLUSTRATIVE CODE]** The video displayed code on screen but the transcript contains none. Below is simplified code that matches the *behavior described*. Names (e.g. `nova-dev`) mirror what the video mentions; details are mine.

## 5.1 Terraform remote backend with S3 locking
**Concept first:** State must live remotely and be locked so two deployments cannot corrupt it. The video highlights `use_lockfile = true` and that no DynamoDB lock table is used.

```hcl
terraform {
  required_version = ">= 1.10"
  backend "s3" {
    key          = "nova/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true      # S3-native locking, no DynamoDB table
    # bucket is passed at init time: -backend-config="bucket=$TF_STATE_BUCKET"
  }
}
```
**Line by line:** `required_version` pins a Terraform version that supports S3 locking; `backend "s3"` says state lives in S3; `key` is the object path; `region` is the bucket region; `use_lockfile` writes a lock object while an operation runs. The bucket name is not hard-coded (it is a secret/variable, as in the demo).
**Common mistake:** Trying to create the state bucket with the same Terraform that uses it, which is why a separate workflow exists.

## 5.2 GitHub Actions deploy workflow (simplified)
```yaml
name: Deploy
on: workflow_dispatch            # "Run workflow" button, as shown in the demo
env:
  AWS_REGION: us-east-1
  TF_VAR_alarm_email:   ${{ secrets.ALARM_EMAIL }}
  TF_VAR_smtp_host:     ${{ secrets.SMTP_HOST }}
  TF_VAR_smtp_port:     ${{ secrets.SMTP_PORT }}
  TF_VAR_smtp_username: ${{ secrets.SMTP_USERNAME }}
  TF_VAR_smtp_password: ${{ secrets.SMTP_PASSWORD }}
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id:     ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      - run: terraform init -backend-config="bucket=${{ secrets.TF_STATE_BUCKET }}"
      - run: terraform validate
      - run: terraform apply -auto-approve
```
**Line by line:** `workflow_dispatch` = manual trigger. `TF_VAR_*` environment variables automatically become Terraform variables (the "TFR alarm email" the trainer reads). `configure-aws-credentials` uses the key secrets (OIDC would replace this with a role to assume). `init/validate/apply` match the stages seen in the video.
**Mistake:** Printing secrets in logs; using `-auto-approve` on production without a plan review.

## 5.3 Cognito user pool (email as username)
```hcl
resource "aws_cognito_user_pool" "this" {
  name                     = "${local.name}-users"
  username_attributes      = ["email"]       # login with email
  auto_verified_attributes = ["email"]       # send verification code
  password_policy { minimum_length = 8 }
}
resource "aws_cognito_user_pool_client" "web" {
  name            = "${local.name}-web"
  user_pool_id    = aws_cognito_user_pool.this.id
  explicit_auth_flows = ["ALLOW_USER_PASSWORD_AUTH", "ALLOW_REFRESH_TOKEN_AUTH"]
}
```
Explains "stores username attributes, verifies using email only". After the verification code is entered, the user is `CONFIRMED`; before that, `UNCONFIRMED`.

## 5.4 API Gateway with JWT authorizer (HTTP API style)
```hcl
resource "aws_apigatewayv2_authorizer" "jwt" {
  api_id           = aws_apigatewayv2_api.this.id
  authorizer_type  = "JWT"
  identity_sources = ["$request.header.Authorization"]
  name             = "cognito-jwt"
  jwt_configuration {
    audience = [aws_cognito_user_pool_client.web.id]
    issuer   = "https://cognito-idp.us-east-1.amazonaws.com/${aws_cognito_user_pool.this.id}"
  }
}
```
It checks the token's signature, issuer, audience and expiry. Lambdas never see invalid requests.

## 5.5 Product Lambda (read from DynamoDB)
```python
import json, os, boto3
table = boto3.resource("dynamodb").Table(os.environ["PRODUCTS_TABLE"])

def handler(event, context):
    result = table.scan()                      # fine for a small catalog
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(result["Items"], default=str),
    }
```
- `os.environ[...]`: table name injected by Terraform (the video notes use of `os`).
- `handler`: entry point; `event` carries the HTTP request; return value becomes the HTTP response.
- **Input:** `GET /products`. **Output:** JSON array of products.
- **Mistake:** `scan` on large tables is slow/costly; use `query` with keys in real systems.

## 5.6 Order Lambda: save + publish event
```python
import json, os, uuid, boto3
events = boto3.client("events")

def handler(event, context):
    body = json.loads(event["body"])
    user = event["requestContext"]["authorizer"]["jwt"]["claims"]["email"]
    order = {"orderId": str(uuid.uuid4()), "email": user, "total": body["total"], "items": body["items"]}
    # save_order(order)  -> DynamoDB/RDS write (omitted)
    events.put_events(Entries=[{
        "Source": "nova.orders",
        "DetailType": "OrderPlaced",
        "Detail": json.dumps(order),
        "EventBusName": "default",
    }])
    return {"statusCode": 202, "body": json.dumps({"orderId": order["orderId"], "status": "received"})}
```
- Takes the **email from the verified JWT claims**, never from the request body (prevents impersonation).
- `put_events` hands the order to EventBridge and returns immediately (`202 Accepted`).

## 5.7 Order processor (SQS consumer)
```python
import json

def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            order = json.loads(json.loads(record["body"])["detail"])  # EventBridge->SQS envelope
            # update_order_status(order["orderId"], "PROCESSED")
        except Exception:
            failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}   # only failed messages are retried
```
Only failed messages return to the queue; after the max receive count they go to the **DLQ**.

## 5.8 Notifier Lambda (SMTP + Parameter Store)
```python
import os, smtplib, json, boto3
from email.message import EmailMessage
ssm = boto3.client("ssm")

def handler(event, context):
    detail = event["detail"]
    password = ssm.get_parameter(Name=os.environ["SMTP_PASSWORD_PARAM"], WithDecryption=True)["Parameter"]["Value"]
    msg = EmailMessage()
    msg["Subject"] = "Your order confirmation"
    msg["From"] = os.environ["FROM_EMAIL"]
    msg["To"] = detail["email"]
    msg.set_content(f"Thanks for shopping at Nova Shop. Total: {detail['total']}")
    with smtplib.SMTP(os.environ["SMTP_HOST"], int(os.environ["SMTP_PORT"])) as s:
        s.starttls(); s.login(os.environ["SMTP_USERNAME"], password); s.send_message(msg)
```
Matches the video: `os` for env variables, `boto3` to fetch the secret from the parameter store, builds email, uses SMTP host/port 587 (STARTTLS).

## 5.9 CloudFront invalidation Lambda (trainer's proposal)
```python
import boto3, time, os
cf = boto3.client("cloudfront")
def handler(event, context):   # triggered by S3 ObjectCreated events
    cf.create_invalidation(
        DistributionId=os.environ["DISTRIBUTION_ID"],
        InvalidationBatch={"Paths": {"Quantity": 1, "Items": ["/*"]},
                           "CallerReference": str(time.time())})
```
Clears all edge caches so new content shows immediately.

## 5.10 WAF rate-limit rule
```hcl
rule {
  name     = "rate-limit-per-ip"
  priority = 1
  action { block {} }
  statement {
    rate_based_statement { limit = 1000  aggregate_key_type = "IP" }
  }
  visibility_config { cloudwatch_metrics_enabled = true  metric_name = "rate-limit"  sampled_requests_enabled = true }
}
```
An IP exceeding 1000 requests in the evaluation window is blocked, the "scammer/spammer" control from the demo.

## 5.11 Alarm to SNS
```hcl
resource "aws_cloudwatch_metric_alarm" "lambda_errors" {
  alarm_name          = "orders-errors"
  namespace           = "AWS/Lambda"
  metric_name         = "Errors"
  dimensions          = { FunctionName = aws_lambda_function.orders.function_name }
  statistic           = "Sum"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  threshold           = 1
  period              = 300
  evaluation_periods  = 1
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
resource "aws_sns_topic_subscription" "admin" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alarm_email
}
```
"Greater than or equal to" is the comparison the video mentions.

**Execution sequence (end to end):** deploy → user signs up → token → `GET /products` → product Lambda → `PUT /cart` → `POST /orders` → order Lambda saves + publishes → EventBridge → SQS + notifier → email → logs in CloudWatch.

---

# 6. Real-World Business Use Cases

| # | Use case | Requirement | Problem | How this design helps | Trade-offs |
|---|---|---|---|---|---|
| 1 | Small retailer / MVP store | Launch fast, low cost | No ops team; traffic spiky (sales) | Serverless pay-per-use; no servers; CloudFront speed | Cold starts; vendor lock-in |
| 2 | Multi-product SaaS back end (the trainer's client) | 4–5 microservices, no infrastructure management | Cost and operations | Lambda per service, isolated data | Harder cross-service queries |
| 3 | Flash-sale / festival traffic | Handle sudden spikes | Back end overload | SQS buffer, WAF rate limit, auto-scaling | Need DLQ/monitoring, eventual consistency |
| 4 | Order notifications | Email on every order | Slow email blocks checkout | Async notifier via EventBridge | Email may arrive a few seconds late |
| 5 | Secure customer accounts | Login without building auth | Security risk of custom auth | Cognito + JWT authorizer | Less customization |
| 6 | Content/pricing updates | Instant offers | Stale cache | Invalidation Lambda | Invalidation cost/complexity |
| 7 | Compliance & audit | Know what happened | No visibility | CloudWatch logs, alarms | Log storage cost |
| 8 | Repeatable environments | Dev/test/prod identical | Manual setup errors | Terraform + CI/CD | Learning curve, state management |

---

# 7. Compare Similar and Related Concepts

### 7.1 Serverless (Lambda) vs EC2 vs Kubernetes
| Aspect | Lambda | EC2 | Kubernetes (EKS) |
|---|---|---|---|
| Server management | None | You patch OS | You manage cluster (partly) |
| Scaling | Automatic per request | Auto Scaling groups | HPA/Cluster autoscaler |
| Cost model | Per invocation/duration | Per instance hour | Cluster + nodes |
| Best for | Spiky, event-driven, moderate | Steady, custom software | Large, complex container platforms |
| Limits | 15 min/request, cold starts | Capacity planning | Operational complexity |
**Trap:** "Serverless is always cheaper". False at high steady load. Trainer says Kubernetes can be better at very large scale.

### 7.2 DynamoDB vs RDS (MySQL/Aurora)
| Aspect | DynamoDB | RDS MySQL |
|---|---|---|
| Model | Key-value/document | Relational tables |
| Scaling | Horizontal, managed | Vertical + read replicas |
| Queries | By key/index | Flexible SQL, joins |
| Connections | HTTP API, no pool problem | Connection-limited → needs **RDS Proxy** |
| Fit | Catalog, cart, sessions | Orders needing transactions/joins |
**Trap:** Mixing both is valid; each service chooses what fits (polyglot persistence).

### 7.3 EventBridge vs SQS vs SNS vs Kafka
| Service | Style | Use |
|---|---|---|
| EventBridge | Event bus, rule-based routing | Route events to many targets |
| SQS | Queue (pull, one consumer group) | Buffering, retries, DLQ |
| SNS | Pub/sub fan-out push | Notifications, alarms |
| Kafka | Replayable log stream | High-throughput streaming (trainer's alternative) |

### 7.4 Authentication vs Authorization; Access keys vs OIDC
| | Access keys | OIDC (role assumption) |
|---|---|---|
| Lifetime | Long-lived secret | Short-lived tokens |
| Risk | Leak = full access | Much lower |
| Setup | Easy | Slightly more setup |
The video used keys and notes OIDC as better/possible. **Trap:** Don't confuse AWS IAM auth for pipeline with Cognito auth for end users.

### 7.5 CloudFront cache vs invalidation vs TTL
TTL = automatic expiry; invalidation = manual/automated purge. Use short TTL for fast-changing files or invalidate on deploy.

### 7.6 Terraform S3 `use_lockfile` vs DynamoDB lock table
| | S3 lockfile | DynamoDB lock |
|---|---|---|
| Extra resource | No | Yes |
| Terraform version | 1.10+ | Older |
| Cost/complexity | Lower | Slightly more |

---

# 8. Advantages, Disadvantages and Trade-offs

**Advantages**
- Low ops: no OS/patch/capacity work.
- Elastic: scales per request; idle = near zero cost.
- Resilient: microservice isolation; queue buffering; DLQ.
- Secure by design: Cognito, JWT, WAF, IAM, private VPC endpoints.
- Repeatable: Terraform + CI/CD.

**Limitations**
- Cold starts and 15-minute per-invocation limit.
- Vendor lock-in (AWS-specific).
- Debugging distributed events is harder (many log groups).
- Eventual consistency in async flows (order shows "received" before "processed").
- Cost surprises at scale; NAT gateway/RDS Proxy/WAF have fixed costs.

**Performance:** CloudFront caching, DynamoDB single-digit ms reads, RDS Proxy reduces connection overhead, split hot Lambdas (per method) and reserve concurrency.
**Scalability:** Regional Lambda concurrency quota (default 1,000, raise if needed), DynamoDB on-demand/auto-scaling, SQS virtually unlimited throughput.
**Security:** Least privilege IAM (not admin), OIDC, secrets in SSM/Secrets Manager, HTTPS everywhere, S3 private behind OAC, WAF, Gmail app passwords.
**Maintainability:** Naming via `locals`, separate state, modular Terraform, clear logging.
**When appropriate:** Small/medium, spiky, event-driven, small team, tight budget.
**When another approach is better:** Extremely high steady load, long-running jobs, latency-critical with no cold starts, heavy relational workloads; consider ECS/EKS/EC2/Aurora.

---

# 9. Scenario-Based Understanding

### Scenario 1 (Easy): Static content update not showing
1. **Requirement:** Marketing changes the homepage banner; users still see the old one.
2. **Challenge:** CloudFront cached the old file (TTL not expired).
3. **Concept:** Cache invalidation (trainer's S3-triggered Lambda idea).
4. **Why:** Edge locations hold copies until TTL ends.
5. **Implementation:** Pipeline step or Lambda calling `create_invalidation` on `/*` (or only changed paths).
6. **Alternatives:** Versioned filenames (`app.3f2a.js`), short TTL for HTML.
7. **What could go wrong:** Too many invalidations cost money; invalidating `/*` for tiny changes is wasteful.

### Scenario 2 (Easy): User can't log in
1. **Requirement:** A student says "it won't let me in".
2. **Challenge:** Cognito status is `UNCONFIRMED`.
3. **Concept:** Email verification before access (shown in the Cognito users list).
4. **Implementation:** Resend the verification code; check the Users tab.
5. **Alternatives:** Admin confirm for testing.
6. **Risks:** Emails landing in spam.

### Scenario 3 (Easy): Admin gets no alarm email
1. Alarm exists but nothing arrives. 2. SNS subscription never confirmed. 3. Concept: SNS confirmation. 4. Click confirm link in the subscription email (Manoj did this). 5. Alternative: SMS/Slack endpoints. 6. Risk: wrong email in `ALARM_EMAIL`.

### Scenario 4 (Intermediate): Flash sale, 100× traffic
1. **Requirement:** Survive a sale. 2. **Challenge:** Back end/DB overloaded, orders lost. 3. **Concepts:** SQS buffer, Lambda concurrency, WAF rate limit, DLQ, CloudWatch alarms. 4. **Why:** Queue absorbs bursts; WAF blocks bots. 5. **Implementation:** Order Lambda returns `202`; SQS triggers processor with batch size and reserved concurrency; DLQ with `maxReceiveCount=3`; alarm on queue age and DLQ depth. 6. **Alternatives:** Provisioned concurrency, Kafka, container platform. 7. **Risks:** Duplicate processing (make processing **idempotent**), downstream DB limits.

### Scenario 5 (Intermediate): Orders slow and DB errors "too many connections"
1. **Requirement:** Orders in MySQL. 2. **Challenge:** Many Lambdas open many connections. 3. **Concept:** **RDS Proxy** connection pooling (video 1:12). 4. **Why:** Reuses warm connections. 5. **Implementation:** Lambda connects to proxy endpoint; credentials in Secrets Manager; Lambda in VPC. 6. **Alternatives:** DynamoDB for orders, Aurora Serverless, Data API. 7. **Risks:** Proxy cost, VPC cold start, pinning.

### Scenario 6 (Intermediate): Team members overwrite each other's infrastructure
1. **Requirement:** Two people deploy. 2. **Challenge:** Concurrent `apply` corrupts state. 3. **Concept:** Remote state + locking (`use_lockfile`). 4. **Implementation:** S3 backend, versioning on bucket, one pipeline as the only deployer. 5. **Alternatives:** Terraform Cloud, DynamoDB locking. 6. **Risks:** Stale lock after crash (use `force-unlock` carefully).

### Scenario 7 (Intermediate): Credentials leaked in a repo
1. Developer committed AWS keys. 2. Attacker could use the pipeline's permissions. 3. Concept: secrets handling + OIDC. 4. Rotate keys immediately, move to OIDC role with least privilege, add secret scanning. 5. Alternative: AWS Secrets Manager. 6. Risk: keys already harvested; check CloudTrail.

### Scenario 8 (Advanced): Customers get charged but no confirmation email
1. **Requirement:** Reliable confirmation. 2. **Challenge:** Notifier Lambda failed (SMTP limit/credential issue). 3. **Concept:** Async retry + DLQ + observability. 4. **Implementation:** Look at notifier log group (START/END/REPORT), check Parameter Store value, SMTP quota; configure retries and DLQ for the notifier; consider Amazon SES instead of Gmail (Manoj says SES was tested). 5. **Alternatives:** SNS email, SES templates. 6. **Risk:** Gmail daily limits/blocked sign-in; duplicate emails on retry.

### Scenario 9 (Advanced): Multi-region availability
1. **Requirement:** Survive a region outage. 2. **Challenge:** Single-region deployment. 3. **Concepts:** Route 53 failover, DynamoDB global tables, replicated S3, Terraform per region. 4. **Implementation:** Deploy stack twice, replicate data, health checks. 5. **Alternatives:** Backup/restore (cheaper, slower RTO). 6. **Risks:** Cost doubles, data conflict, Cognito is regional (design needed).

### Scenario 10 (Advanced): Growth to millions of users, costs rising
1. **Requirement:** Reduce cost at high steady load. 2. **Challenge:** Lambda + RDS Proxy + WAF fees add up. 3. **Concept:** Serverless vs containers trade-off (trainer: Kubernetes for very large loads). 4. **Implementation:** Measure cost per request; move hot, steady services to ECS/Fargate/EKS; keep bursty ones on Lambda. 5. **Alternatives:** Savings Plans, Graviton, provisioned concurrency. 6. **Risks:** More ops burden, migration risk.

---

# 10. Interview Preparation

Each answer: direct answer → reasoning → example → follow-ups. Where I add facts beyond the video, it is background knowledge.

## A. Fundamental Questions

**A1. What is serverless?**
*Answer:* A model where the cloud provider manages servers, scaling and patching; you deploy code/config and pay for usage.
*Reasoning:* Servers still exist; you don't operate them.
*Example:* Lambda runs a product-listing function only when called.
*Follow-ups:* Name serverless services in this project. (Lambda, API Gateway, S3, DynamoDB, SQS, EventBridge, Cognito.)

**A2. What does each service do in this project?**
*Answer:* S3 hosts front end; CloudFront delivers it globally; WAF filters requests; Cognito authenticates; API Gateway routes; Lambda runs logic; DynamoDB/RDS store data; EventBridge/SQS handle async; CloudWatch/SNS monitor and alert; Terraform/GitHub Actions deploy.
*Follow-up:* Which are in the request path and which are background? (Order events + notifier are background.)

**A3. What is JWT and why do we need it?**
*Answer:* A signed token proving identity and claims. API Gateway verifies it without calling a database.
*Example:* After login Cognito returns a JWT; every API call carries `Authorization: Bearer <token>`.
*Follow-up:* Where do you store it? Discuss memory vs cookies, XSS/CSRF trade-offs.

**A4. What is a CDN?**
*Answer:* Edge caches near users reduce latency. CloudFront is AWS's.
*Follow-up:* What is TTL? What is an origin?

**A5. What is Infrastructure as Code?**
*Answer:* Defining infra in version-controlled files so it is repeatable and reviewable.
*Example:* Terraform creates the whole stack.

**A6. What is a queue and why use it?**
*Answer:* A buffer that decouples producers and consumers and absorbs spikes.
*Follow-up:* What is SQS standard vs FIFO?

**A7. What is a dead-letter queue?**
*Answer:* A queue that receives messages which repeatedly failed processing (after `maxReceiveCount`) so you can inspect/replay them.
*Note:* The trainer described it as storing requests that failed/not processed; the precise trigger is repeated failures.
*Follow-up:* How do you monitor it? Alarm on DLQ depth.

## B. Conceptual Questions

**B1. Why Lambda instead of EC2 here?**
*Answer:* No OS management/patching, automatic scaling, pay per use; fits unpredictable moderate traffic and small team.
*Reasoning:* From the video: they didn't want to manage servers or pay for idle server hours.
*Follow-up:* When would EC2/containers win? Steady heavy load, long-running tasks.

**B2. Lambda has a 15-minute limit; how can the app serve thousands of users?**
*Answer:* The limit is per invocation; Lambda runs many invocations concurrently, each short-lived.
*Reasoning:* Each concurrent request gets its own environment.
*Follow-ups:* What's the default concurrency limit? (1,000 per region by default, adjustable.) What is a cold start?

**B3. Why separate Lambdas for products, cart and orders?**
*Answer:* Isolation (failures, deployment, permissions), independent scaling, least-privilege IAM per function.
*Trade-off:* More functions to manage; the trainer notes you could even split by HTTP method.
*Follow-up:* Does splitting raise the total concurrency limit? No, shared account pool unless reserved.

**B4. Why three data stores/tables?**
*Answer:* Each service owns its data, so schema/outage/scaling are independent (video: "easier to organize and maintain").
*Follow-up:* What is the downside? Cross-service joins, consistency.

**B5. How does the async order flow work and why?**
*Answer:* Order Lambda saves and publishes an event to EventBridge, returns quickly; EventBridge routes to SQS and notifier; consumers process in background.
*Reasoning:* Customer shouldn't wait for email/processing; resilience to downstream failures.
*Follow-up:* How do you avoid duplicate processing? Idempotency keys.

**B6. How does Cognito + API Gateway secure the API?**
*Answer:* Cognito issues JWT; API Gateway's authorizer verifies signature/expiry/audience; invalid requests never reach Lambda.
*Follow-up:* Difference between ID token and access token?

**B7. Why use CloudFront in front of S3? Why not make the bucket public?**
*Answer:* Performance, security (OAC keeps bucket private), WAF, HTTPS.

**B8. Why RDS Proxy?**
*Answer:* Lambda can create many short connections that exhaust DB resources; proxy pools and reuses connections (video 1:12).
*Follow-up:* Why is this not needed for DynamoDB? It uses HTTP API calls with no persistent connection limit.

**B9. Why a separate step to create the Terraform state bucket?**
*Answer:* Backend bucket must exist before `terraform init`; a bootstrap workflow creates it.

**B10. What is the purpose of `use_lockfile = true`?**
*Answer:* Prevents concurrent state changes using a lock object in S3, no DynamoDB table needed (video 49:52).

## C. Practical Implementation Questions

**C1. How do you pass secrets (SMTP password) to Terraform in GitHub Actions?**
*Answer:* Store in GitHub Secrets and expose as `TF_VAR_*` env vars; Terraform writes them to SSM Parameter Store; Lambda reads with decryption. Mark Terraform variables `sensitive = true`.
*Follow-up:* Is the value stored in state? Yes, so state bucket must be encrypted and private.

**C2. Write a Lambda handler for `GET /products`.**
*Answer:* See Section 5.5: read table name from env var, query/scan DynamoDB, return `{"statusCode":200,"body":json}`.
*Follow-up:* Why `default=str`? DynamoDB Decimal types aren't JSON serializable.

**C3. How would you implement partial batch failure with SQS and Lambda?**
*Answer:* Enable `ReportBatchItemFailures` and return `batchItemFailures` (Section 5.7).

**C4. How do you attach an IAM role to a Lambda and restrict it?**
*Answer:* Create an `aws_iam_role` with Lambda trust policy, attach policy with only required actions (`dynamodb:GetItem` on that table ARN), pass `role` to the Lambda. The video says broad admin permission is possible for convenience, but least privilege is better.

**C5. How do you trigger the notifier on every order?**
*Answer:* EventBridge rule matching `source = nova.orders`, `detail-type = OrderPlaced`, target = notifier Lambda, plus Lambda permission for `events.amazonaws.com`.

**C6. How do you invalidate CloudFront after deploying?**
*Answer:* `aws cloudfront create-invalidation --distribution-id ID --paths "/*"` in the pipeline or the S3-triggered Lambda (Section 5.9).

**C7. How do you connect to the CloudWatch logs to debug an order?**
*Answer:* Find the log group `/aws/lambda/<function>`, open the newest stream, search by request ID; REPORT line shows duration/memory.

## D. Scenario-Based Questions

**D1. Orders sometimes arrive twice. Why and how to fix?**
*Answer:* SQS is at-least-once; retries can duplicate. Make the processor idempotent (conditional write on `orderId`), or use FIFO queues with deduplication IDs.

**D2. Spike causes failures at the database. What do you do?**
*Answer:* Buffer with SQS, limit consumer concurrency, add RDS Proxy, scale DB (Aurora), cache reads.

**D3. A user complains that the site shows outdated prices.**
*Answer:* Cache TTL; add invalidation or avoid caching dynamic API responses.

**D4. Customers aren't receiving emails but orders succeed.**
*Answer:* Check notifier logs, SMTP credentials/limits, EventBridge rule/target, DLQ; add retry + alarm.

**D5. A bot hammers the login endpoint.**
*Answer:* WAF rate-based rule (per-IP), Cognito advanced security/CAPTCHA, API throttling.

**D6. Security review flags long-lived keys.**
*Answer:* Migrate to GitHub OIDC with IAM role; short-lived tokens, least privilege.

## E. Architecture and Design Questions

**E1. Draw and explain the architecture.** Use Section 4.2 diagram; describe request path, async path, monitoring, CI/CD.
**E2. How would you scale to 10× traffic?** Lambda concurrency quota increase, reserved concurrency for critical functions, DynamoDB on-demand, SQS buffering, CloudFront caching of cacheable APIs, WAF.
**E3. Where are the single points of failure?** Single region, RDS single instance (use Multi-AZ), SMTP provider; mitigate with multi-AZ, DLQs, alternate email provider.
**E4. How would you reduce cost?** Right-size Lambda memory, avoid NAT (use VPC endpoints, as done), caching, on-demand DynamoDB for spiky loads, review RDS Proxy need.
**E5. How would you secure the system end to end?** WAF, HTTPS, Cognito/JWT, least-privilege IAM, private S3 with OAC, secrets in SSM/Secrets Manager, encrypted state, CloudTrail.
**E6. Why choose database-per-service and what's the cost?** Independence vs. harder joins and distributed transactions; use events (saga) for cross-service workflows.
**E7. When to choose Kafka over SQS/EventBridge?** Need replay, ordering at scale, multiple independent consumers of the same stream; trainer lists Kafka as an alternative.

## F. Tricky Follow-up Questions

**F1. "Serverless means no servers, right?"** No: servers exist but you don't manage them.
**F2. "Is DynamoDB unlimited?"** The trainer says so, but there are quotas and hot-partition limits; practically very scalable, not infinite.
**F3. "Does Lambda handle 10,000 concurrent requests by default?"** The trainer says 10,000; the standard default is 1,000 per region (requestable increase). Say so politely in an interview.
**F4. "If you create many Lambdas, do you pay more?"** No, you pay for invocations/duration, not for function count (trainer's point, correct).
**F5. "Why not store users in DynamoDB?"** Cognito already handles it securely, including verification and token issuance.
**F6. "Is a DLQ for when the backend is busy?"** No. A busy backend leaves messages in the main queue; DLQ is for repeatedly failing messages.
**F7. "Terraform state contains secrets?"** Yes it can; protect it with encryption, restricted access, versioning.
**F8. "EventBridge or SQS, which do you need?"** Both can coexist: EventBridge routes, SQS buffers/retries.
**F9. "Why CloudFront in front of API Gateway too?"** Single domain, WAF, caching of GET, avoid CORS issues; trade-off is extra hop/cost.
**F10. "What if two people deploy at once?"** Locking prevents it; a lock error is expected, don't force-unlock without checking.

## G. Experienced Developer Questions (≈5 years)

**G1. How do you make order processing exactly-once from the user's perspective?**
*Answer:* True exactly-once is hard; implement at-least-once delivery + idempotent consumers (unique order ID, conditional writes, deduplication). Use outbox pattern if DB write and event publish must be atomic.
*Follow-up:* What if the DB write succeeds but `put_events` fails? Outbox/transaction + retry.

**G2. Design the observability strategy.**
*Answer:* Structured JSON logs with correlation/request IDs, metrics (errors, duration, throttles, queue age, DLQ depth), alarms to SNS, tracing with X-Ray, dashboards, log retention policies.

**G3. How do you handle schema/data evolution across microservices?**
*Answer:* Versioned event schemas (EventBridge schema registry), backward-compatible changes, contract tests.

**G4. How do you test and promote changes?**
*Answer:* Separate dev/test/prod (trainer says test in a dev environment, load-test with JMeter/LoadRunner first), per-environment Terraform workspaces/state, plan review, approvals, rollback via versioned Lambda aliases.

**G5. Cold starts: how do you mitigate?**
*Answer:* Smaller packages, lighter runtimes, provisioned concurrency for critical paths, avoid VPC where unnecessary, keep connections outside handler.

**G6. Compare keys vs OIDC for CI and explain how OIDC works.**
*Answer:* GitHub issues a short-lived signed token; AWS IAM trusts GitHub as an identity provider; the workflow assumes a role with `sts:AssumeRoleWithWebIdentity`; no stored secret.

**G7. How would you migrate orders from DynamoDB to RDS safely (as in the video's change)?**
*Answer:* Dual write or change stream, backfill, verify, cutover behind a feature flag, keep rollback path; update IAM/VPC/Proxy and test thoroughly.

**G8. How do you explain this project in 2 minutes?**
*Answer template:* "Serverless e-commerce on AWS: S3+CloudFront+WAF front end; Cognito JWT auth; API Gateway→Lambda microservices; DynamoDB/RDS data; EventBridge+SQS for async order processing with DLQ; CloudWatch+SNS monitoring; Terraform and GitHub Actions for repeatable deployment, with S3-native state locking. Chosen for cost, no server management, and scale."

---

# 11. End-to-End Practical Example

## 11.1 Business requirement
"A small retailer wants an online store for 5,000 daily users with sale-day spikes, almost no ops work, secure login, order confirmation emails, and minimal monthly cost."

## 11.2 Architecture
Use the diagram in 4.2.

## 11.3 Components and build order (matches the video's order)
1. Create GitHub repo; add secrets (AWS keys, SMTP, alarm email).
2. Run **state bucket** workflow; save bucket name in `TF_STATE_BUCKET`.
3. Run **deploy** workflow (Terraform): S3, CloudFront, WAF, Cognito, API Gateway, Lambdas, IAM, DynamoDB, VPC, RDS+Proxy, SQS(+DLQ), EventBridge, CloudWatch, SNS.
4. Confirm the SNS subscription email.
5. Upload front-end build to S3 (via GitHub Actions); optionally invalidate cache.
6. Open the CloudFront URL and test.

## 11.4 Execution flow
```mermaid
flowchart TD
  A[Open site via CloudFront] --> B[Sign up with email]
  B --> C[Cognito sends verification code]
  C --> D[Confirm code -> account CONFIRMED]
  D --> E[Login -> JWT]
  E --> F[GET /products]
  F --> G[PUT /cart add keyboard]
  G --> H[POST /orders checkout]
  H --> I[Order Lambda saves + publishes event]
  I --> J[EventBridge]
  J --> K[SQS -> processor]
  J --> L[Notifier -> email]
  K -.fail x N.-> M[DLQ + alarm]
```

## 11.5 Data flow with sample data
- **Request:** `POST /orders` with `{"items":[{"sku":"KB-01","qty":1}],"total":79.50}` and `Authorization: Bearer <JWT>`.
- **Order record:** `{orderId: "c1f…", email: "user@example.com", total: 79.50, status: "RECEIVED"}`.
- **Event:** `OrderPlaced` with the same detail.
- **Response:** `202 {"orderId":"c1f…","status":"received"}`.
- **Expected side effects:** order status becomes `PROCESSED`; email "Thanks for shopping at Nova Shop… total 79.50" arrives (as in the demo); log lines appear in the notifier log group.

## 11.6 Error scenarios
| Failure | Behaviour | Fix |
|---|---|---|
| Unverified user | Can't proceed (Cognito) | Verify code |
| Missing/expired JWT | 401 from API Gateway | Re-login/refresh |
| Too many requests from an IP | WAF blocks | Whitelist or raise limit |
| Processor throws | SQS retries → DLQ | Inspect DLQ, fix, redrive |
| SMTP failure | Notifier error in logs; alarm email | Check creds/quota; use SES |
| DB connection exhaustion | Slow/failed orders | RDS Proxy, concurrency limits |
| Stale site | Old cache | Invalidate |

---

# 12. Common Mistakes and Misconceptions

| Misconception | Why it happens | Reality | How to avoid |
|---|---|---|---|
| "Serverless = no servers" | Marketing name | Servers are managed by AWS | Use "no server management" |
| "Lambda can only run 15 minutes so it can't serve many users" | Confusing per-invocation limit with app uptime | Many short concurrent invocations | Explain concurrency |
| "Lambda concurrency default is 10,000" (said in the video) | Simplification | Default is 1,000 per region, adjustable | Verify in Service Quotas |
| "DynamoDB is unlimited" | Marketing/simplification | Very scalable but has quotas and cost | Design keys well |
| "DLQ stores requests when backend is busy" | Loose explanation | Stores messages that failed repeatedly | Learn `maxReceiveCount` |
| "More Lambdas = more concurrency" | Misunderstanding shared limits | Shared account pool | Use reserved concurrency |
| "Terraform state bucket can be created by the same code that uses it" | Chicken-and-egg | Bootstrap separately | Two workflows |
| "Admin permissions are fine" | Convenient in demos | Violates least privilege | Scope IAM roles |
| "Users are stored in my DB" | Habit | Cognito stores them | Use Cognito attributes/groups |
| "Skipping SNS confirmation is OK" | Forgetting email | No alerts until confirmed | Confirm immediately |
| "Public S3 bucket for website" | Older tutorials | Use CloudFront OAC | Keep bucket private |
| "Cache will update instantly" | Ignoring TTL | Needs TTL expiry or invalidation | Plan invalidation |
| "Just test in prod" | Time pressure | Test in dev first (trainer) | Separate environments + load test |
| "One DB table fits all" | Relational thinking | Separate by service | Database-per-service |
| "Put the SMTP password in code" | Quick demo | Use secrets/SSM | Secrets + SSM |
| "Memorize the project without understanding" | Interview pressure | Interviewers probe *why* | Practice explaining trade-offs |

---

# 13. Quick Revision Notes (10–15 minutes)

**One-line summary:** Serverless AWS e-commerce: CloudFront+S3+WAF → Cognito JWT → API Gateway → Lambdas → DynamoDB/RDS; async via EventBridge+SQS(+DLQ); CloudWatch+SNS; Terraform+GitHub Actions.

**Key definitions**
- **Serverless:** provider manages servers; pay per use.
- **Lambda:** event-driven function; 15 min max per invocation; concurrent execution.
- **API Gateway:** managed API entry; routes + authorizes.
- **Cognito:** managed users + JWT.
- **JWT:** signed token with claims.
- **DynamoDB:** managed NoSQL.
- **EventBridge:** event router; **SQS:** queue; **DLQ:** failed message parking; **SNS:** notifications.
- **CloudFront:** CDN; **TTL/invalidation:** cache lifetime/purge.
- **WAF:** web firewall; **rate limit per IP** rule.
- **RDS Proxy:** connection pooling for databases.
- **Terraform:** IaC; **state** in S3; `use_lockfile=true` for locking.
- **GitHub Actions:** CI/CD; secrets for credentials.

**Key facts from the video**
- 4 Lambdas (catalog/products, cart, orders, notifier/order processing).
- Tables: products, cart (orders in RDS in demo; unclear).
- Secrets: AWS keys, TF state bucket, alarm email, SMTP host/port/username/password.
- SMTP: Gmail, port 587; password read from Parameter Store.
- Two S3 buckets (state, front end); two CloudFront origins (S3, API GW); WAF with two rules.
- VPC with two private subnets, endpoints for DynamoDB and S3.
- Deployment ~15–20 minutes; demo CloudFront URL, HTTPS can be added; Route 53 optional.
- Deploy order: state bucket → deploy infra → app content via CI/CD.
- Test in dev first; load test (JMeter/LoadRunner).

**Execution flow:** Browse → login → JWT → API → Lambda → DB; order → event → queue → processor + email; logs → CloudWatch; alarm → SNS.

**Important differences:** Lambda vs EC2 vs K8s; DynamoDB vs RDS; SQS vs EventBridge vs SNS vs Kafka; TTL vs invalidation; keys vs OIDC; S3 lock vs DynamoDB lock.

**Corrections to remember:** Lambda default concurrency 1,000; DynamoDB not literally unlimited; DLQ = repeatedly failed messages.

**Interview talking points:** requirement-driven design, cost awareness, decoupling, least privilege, idempotency, observability, IaC repeatability.

**Honest caveat to mention:** In the demo, orders moved to RDS+Proxy; the original design used DynamoDB for all three tables.

---

# 14. Final Knowledge Check

## 14.1 Conceptual questions (15)
1. What does "serverless" actually mean?
2. Why did the trainer's client reject Kubernetes initially?
3. Explain the role of S3, CloudFront and WAF in the front end.
4. What does Cognito store and why isn't a user table needed?
5. What is a JWT and how does API Gateway use it?
6. Why is the Lambda 15-minute limit not a problem for web requests?
7. Why split product, cart and order into separate Lambdas?
8. Why separate data stores per service?
9. Explain asynchronous order processing and its customer benefit.
10. Difference between EventBridge and SQS roles in the flow.
11. What is a dead-letter queue and when does a message go there?
12. Why do we need RDS Proxy with Lambda and MySQL?
13. Why is a separate state-bucket workflow needed?
14. What does `use_lockfile = true` replace?
15. Why is the CloudFront cache a problem after front-end updates, and how can it be solved?

## 14.2 Practical questions (10)
1. Write the skeleton of a Lambda handler returning JSON from DynamoDB.
2. How do you pass an SMTP password from GitHub Secrets to Lambda securely?
3. Write the Terraform backend block with S3 locking.
4. How do you configure an SQS event source with partial batch failure?
5. How do you create an EventBridge rule for `OrderPlaced` events?
6. Which command invalidates a CloudFront distribution?
7. How do you add a rate-based WAF rule per IP?
8. How do you confirm an SNS email subscription and test the alarm?
9. How do you find why a specific order email wasn't sent using CloudWatch?
10. How would you limit a Lambda's IAM role to one DynamoDB table?

## 14.3 Scenario-based questions (10)
1. Sale day: queue grows rapidly; what do you check and change?
2. Duplicate order confirmation emails are sent; why and fix?
3. Users report old prices; what is wrong?
4. DB errors "too many connections" appear; what do you do?
5. Admin gets no alarm emails; how to debug?
6. A key leaked on GitHub; list your response steps.
7. A new region requirement: outline design changes.
8. Costs doubled this month; how do you investigate?
9. One microservice has a bug that crashes it; how does the architecture limit the impact?
10. You must move orders from DynamoDB to MySQL with zero downtime.

## 14.4 Tricky interview questions (5)
1. The trainer says Lambda handles 10,000 concurrent requests by default. Is that right?
2. If DynamoDB is "unlimited", why do we still worry about partition design and cost?
3. If the notifier Lambda succeeds but the processor fails, what does the customer see and what is the data state?
4. Is using admin IAM permissions acceptable in this project? When not?
5. Does Terraform's state file contain secrets, and what does that imply?

---

# Answer Key

## Conceptual (1–15)
1. Servers exist but AWS provisions, patches and scales them; you pay per usage.
2. A Kubernetes cluster is expensive and needs management; the client had a limited budget and didn't want to manage infrastructure.
3. S3 stores files; CloudFront caches and serves them globally with low latency; WAF filters unwanted requests (including rate limiting).
4. Cognito stores user identities and credentials, handles verification and issues tokens; therefore no custom user table is required.
5. JWT is a signed token proving identity; API Gateway verifies signature/expiry/audience and rejects invalid requests before invoking Lambda.
6. The limit is per invocation; many short invocations run concurrently, each finishing in milliseconds–seconds.
7. Isolation of failures, independent scaling/deployments, least-privilege IAM; trade-off is more components.
8. Prevent one service's outage/schema change from affecting others; trade-off is difficult cross-service joins.
9. Order Lambda stores and publishes an event then returns quickly; slow work (processing, email) happens in the background, so the customer isn't kept waiting and spikes are absorbed.
10. EventBridge routes events to targets by rules; SQS buffers messages so consumers process at their own pace with retries.
11. A DLQ holds messages that failed processing repeatedly (after the max receive count); used for inspection and replay. (The trainer described it more loosely.)
12. Lambda can open many short connections that overload MySQL; RDS Proxy pools and reuses connections.
13. Terraform needs the backend bucket to exist before init; bootstrapping separately solves the chicken-and-egg problem.
14. It replaces the DynamoDB lock table by using a lock file in S3.
15. Edge caches serve old content until TTL expires; fix with invalidation (pipeline or S3-triggered Lambda), short TTLs or versioned filenames.

## Practical (1–10)
1. `boto3.resource("dynamodb").Table(os.environ["T"])`, `scan/query`, return `statusCode`, headers, `json.dumps(items, default=str)`.
2. Store in GitHub Secret → `TF_VAR_smtp_password` → Terraform writes SSM SecureString → Lambda `get_parameter(WithDecryption=True)`; mark variable sensitive.
3. `terraform { backend "s3" { key=..., region=..., use_lockfile=true } }` with the bucket passed at init.
4. `aws_lambda_event_source_mapping` with `function_response_types = ["ReportBatchItemFailures"]`; handler returns `batchItemFailures`.
5. `aws_cloudwatch_event_rule` with an event pattern on `source`/`detail-type`, a target (Lambda/SQS), and `aws_lambda_permission` for events.
6. `aws cloudfront create-invalidation --distribution-id <id> --paths "/*"`.
7. A `rate_based_statement` rule with `aggregate_key_type = "IP"` and `action { block {} }` in the web ACL.
8. Click the confirmation link in the AWS email; test by setting the alarm to ALARM state (`aws cloudwatch set-alarm-state`) or inducing an error.
9. Open the notifier log group, find the request ID near the order time, read START/ERROR/REPORT lines; check SMTP and Parameter Store errors.
10. Create a policy allowing only required actions (e.g. `dynamodb:GetItem`, `Query`) on that table's ARN and attach it to the function's role.

## Scenario (1–10)
1. Check queue depth/age, consumer concurrency and errors; scale consumers within DB limits, check DLQ, add WAF rate limits, ensure Order Lambda returns quickly.
2. SQS at-least-once delivery/retries or a double-triggered rule; add idempotency (processed flag, conditional write) and review retry settings.
3. CloudFront TTL; invalidate or shorten TTL; avoid caching dynamic API responses.
4. Add/verify RDS Proxy, reduce concurrency, reuse connections outside handler, scale DB, consider DynamoDB for hot paths.
5. Confirm SNS subscription, check alarm threshold/state, correct email, spam folder, alarm actions pointing at topic.
6. Revoke/rotate keys, review CloudTrail, remove from repo history, move to OIDC, add secret scanning and least privilege.
7. Parameterize Terraform by region, replicate data (global tables/S3 replication), Route 53 health checks, per-region Cognito strategy, test failover.
8. Use Cost Explorer by service; look for NAT, RDS/Proxy, WAF, data transfer, Lambda memory/duration; optimize or move heavy steady workloads.
9. Separate Lambdas/tables isolate failures; API Gateway returns errors for that route only; alarms notify; others keep working.
10. Dual-write or change data capture, backfill and compare, switch reads via flag, monitor, then retire old table; keep rollback.

## Tricky (1–5)
1. Not quite: default regional concurrency is 1,000 (adjustable). The trainer's main point (many concurrent short requests) is right.
2. Quotas, hot partitions and cost still exist; "unlimited" is a simplification of "very scalable".
3. The customer sees the order accepted and gets the email, but the order status stays unprocessed; the message retries and then DLQ; alarm should fire. Fix by making notification depend on a successful state or accept as designed with clear status.
4. Convenient for demos (as Manoj says) but unacceptable in production; use least privilege.
5. Yes, it can contain sensitive values; encrypt, restrict access, enable versioning, avoid unnecessary secrets in state.

---

*End of guide. If you'd like, I can add a version tailored to a specific role (e.g., cloud architect interview) or turn Section 14 into an interactive quiz.*
