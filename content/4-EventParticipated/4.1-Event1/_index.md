---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “AWS Cloud & AI Day 2026: HCMC Watch Party”

### Event Objectives

AWS Cloud & AI Day is a one-day event that brings AWS knowledge, cloud technologies, and AI innovations to developers, IT professionals, business leaders, and technology enthusiasts. At the HCMC Watch Party, I followed the Hanoi event together with other interns.

The event showed how cloud computing and AI can be applied to real business and technical problems. The main topics were Agentic AI, data analytics, cloud migration, industry solutions, and modern application development. It was also a chance to hear AWS experts and customers talk about their real experiences and the current trends in cloud and AI.

### Speakers

- **H.E. Jennifer Wicks** — U.S. Ambassador to Vietnam
- **Dr. Werner Vogels** — CTO, Amazon.com
- **Eric Yeo** — Country General Manager Malaysia, Vietnam, Indochina, AWS
- **Mai Le** — Director of Product Management, Katalon
- **Dr. Jens Lottner** — Chief Executive Officer, Techcombank

### Key Highlights

#### Agentic AI

Agentic AI was one of the biggest topics of the day. It describes AI that does more than answer a single question: it becomes part of a system that helps users complete more complex tasks. This changed how I picture AI inside an application. It is not only a chat window but can also be one component in a larger workflow.

#### Data Analytics

The sessions on data analytics showed that data is the foundation of both AI and business applications. An organization has to collect, process, and analyze its data properly before it can get real value from AI.

#### Cloud Migration

Cloud migration was presented as a way to move existing infrastructure and applications to the cloud while thinking about scalability, cost, reliability, and modernization. I understood that migration is not just moving servers into AWS. Teams should also decide whether the application needs to be modernized on the way.

#### Modern Application Development

The event introduced modern ways of building applications on the cloud, where scalability, flexibility, availability, and efficient use of resources are part of the design from the start. Knowing these principles helps me choose AWS services more carefully for a project.

#### Industry Solutions

Speakers from real organizations showed how they use cloud and AI in practice. These examples made it clear that AWS technologies are not only for experiments. They solve practical problems in different industries.

### Key Takeaways

#### Technical Perspective

- Cloud is the foundation for AI. AI needs computing power, storage, networking, security, and scalable infrastructure, and platforms such as AWS provide all of them.
- Agentic AI moves AI from answering questions to taking part in application workflows.
- Data must be collected and processed well before AI can be useful, so data quality and data pipelines matter as much as the model.

#### System Design Mindset

The most important lesson was to understand the business problem before choosing technology. Instead of picking an AWS service first, a developer should ask:

- What problem needs to be solved?
- Who are the users?
- What data is needed?
- What must the system achieve?
- What technical and business constraints exist?

Only after these answers are clear should the cloud and AI services be selected.

#### Modernization Perspective

Cloud migration is also a chance to modernize an application, not just to copy the same architecture to a new place. Depending on the case, this can mean using managed services, serverless technologies, modern application architectures, and AI capabilities.

### Applying to My FCAJ Project

The ideas from this event apply directly to my FCAJ project, the AWS Phishing Detection Engine. It is a serverless system that gives a link, an email, or a file a Trust Score from 0 to 100 together with clear reasons. I work on the detection workers and the Scoring Engine.

Following the lesson to start from the problem, I defined the need first: people often receive a suspicious link, email, or attachment and need a fast and understandable answer about whether it is safe. From that requirement, the architecture follows:

- **Amazon API Gateway** → receive scan requests and return results
- **Amazon SQS** → decouple requests from analysis, with separate queues for fast scans and file scans
- **AWS Lambda** → run the detection workers and the Scoring Engine
- **Amazon DynamoDB** → store scan jobs and a result cache with TTL
- **Amazon S3** → receive uploaded files through presigned URLs
- **AWS Systems Manager Parameter Store** → keep third-party API keys out of the code

The event also made me think about three more points for my project:

- **Data**: the data analytics sessions reminded me that a verdict is only as good as the data behind it. That is why the engine combines local analysis with external reputation sources such as VirusTotal, Google Safe Browsing, URLhaus, and MalwareBazaar, and reports a confidence level.
- **Where AI fits**: after the Agentic AI discussion, I see AI as a possible next step, for example to analyze email text or to explain results in plain language. For now I keep the scoring rule-based because users need to trust and understand the verdict, and any AI output would need clear guardrails.
- **Security and responsible use of data**: the project handles suspicious links and files that may contain sensitive information, so I focus on SSRF protection, least-privilege IAM roles, API keys stored outside the code, and care when files are sent to third-party services.

### Event Experience

#### Learning from AWS Experts

The event was a chance to learn about current developments in cloud and AI directly from AWS experts and industry leaders. Hearing speakers from different backgrounds showed me cloud and AI from several angles: technology, business, and product development.

#### Exploring Current AI Trends

The discussion about Agentic AI was the most interesting part for me. It showed how the role of AI is changing. Instead of seeing AI only as a chatbot, I now think more about how AI can become part of a complete application workflow.

#### Understanding Enterprise Cloud Adoption

The real-world perspectives from companies such as Techcombank and Katalon showed that adopting cloud and AI is more than a technical task. Organizations also have to consider business value, security, scalability, cost, and the impact on their existing systems.

#### Lessons learned

The key lesson is that cloud and AI should be treated as tools to solve real problems, not as technologies to use just because they are new. This event pushed me to approach my FCAJ project in a more practical order: understand the problem and the requirements first, then design the architecture and select the AWS services.

#### Some event photos

![alt text](5a10d735-9fec-49ed-a2b8-9dd12f545954.jpg)
![alt text](8b5dcf0f-e215-4134-9d40-8b96fd1afe28.jpg)
![alt text](e963fdb6-f8b6-40b4-8605-68310d83126d.jpg)


> Overall, the event gave me more than new knowledge about cloud and AI. It changed the way I start a project: from choosing tools first to understanding the problem first.
