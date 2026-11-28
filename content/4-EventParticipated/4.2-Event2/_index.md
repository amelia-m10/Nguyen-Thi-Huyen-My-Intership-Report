---
title: "Event 2"
date: 2026-11-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy it verbatim** into your report, including this warning.
{{% /notice %}}

# Summary Report: “AWS Cloud Architecture, Software Factories, and Career Growth”

### Event Objectives

The event was designed to give participants a well-rounded view of modern cloud development — from architectural best practices and serverless computing to real-world lessons learned by engineering teams building at scale. Beyond the technical content, the sessions offered career-focused insights on navigating internships in the cloud industry, bridging the academic-to-professional transition, and contributing effectively to open-source projects.

### Speakers

- **Thinh Nguyen** — SYL Solution
- **Henry Duc Bui** — CloudThinker
- **Hung Tran** — NAB
- **Dao Luong** — FCAJ
- **Khang Duong** — FCAJ
- **Tuan Tran** — FCAJ

### Key Highlights

#### Building Software Factories at Scale

The opening session introduced the concept of "software factories" — a systematic approach to scaling software development across engineering teams. The discussion highlighted that sustainable growth in software projects requires more than clean code; it demands standardized workflows, automation pipelines, and institutional knowledge from teams with real enterprise experience. This session gave me a clearer picture of what engineering excellence looks like beyond individual projects. 

#### Bridging the Gap Between Education and Industry

This session offered an honest assessment of what cloud-ready graduates should bring to the table. The key message was that university training alone isn't enough — practical exposure through side projects, cloud certifications, and industry events is what helps bridge the gap between academic learning and real business expectations.

#### Rethinking Serverless with AWS Lambda

A technical highlight of the event was an in-depth session on AWS Lambda Web Functions. The speaker walked through how native HTTP support and 128-request multi-concurrency are transforming the serverless landscape. Through live performance benchmarks comparing Lambda with Docker on EC2/ECS, I gained a clearer understanding of how eliminating adapter overhead and leveraging Active CPU Billing can significantly improve both latency and cost efficiency.

#### Building Asynchronous Systems with Amazon SQS

This session explored how Amazon SQS fits into modern cloud architecture. The speaker explained the importance of decoupling services through asynchronous messaging and demonstrated concrete design patterns for implementing SQS in production systems. It reshaped how I think about service communication and system reliability under load. 

#### Career Growth: Internships and Open-Source Contributions

The career-focused segment of the event was particularly engaging. A speaker shared their firsthand experience from a 3-month AWS internship, detailing how AWS services were applied to real business problems. Another session on open-source contributions provided a practical roadmap for making a first contribution, sustaining the habit, and using it as a career accelerator. 

### Key Takeaways

#### Technical Perspective

- Serverless is evolving quickly. AWS Lambda's multi-concurrency and Active CPU Billing are making it a strong alternative to container-based deployments in many scenarios.
- Decoupled architectures using Amazon SQS are essential for building reliable, scalable cloud systems that can handle variable workloads without bottlenecks.
- Scaling software development effectively means adopting standardized engineering practices — not just writing better individual code. 

#### System Design Mindset

The architectural sessions reinforced a key principle: selecting the right compute and messaging model is as important as the implementation itself. For any cloud workload, the fundamental decision is whether the task is better served synchronously (via an optimized Lambda function) or asynchronously (via a decoupled SQS queue). Getting this wrong leads to performance bottlenecks and reliability issues.  

#### Career Perspective

The event made clear that breaking into the cloud industry requires more than studying documentation. Internships, hands-on projects, and open-source contributions are what allow candidates to stand out. Building in public and showing real work is increasingly what employers look for. 

### Applying to My FCAJ Project

The insights from this event are directly applicable to my FCAJ project — an AWS Serverless Legal RAG Assistant. I had already established the core stack using Amazon Bedrock Knowledge Bases, API Gateway, DynamoDB, and a React frontend on S3. However, the Lambda and SQS sessions opened up new optimization paths:

- **Lambda Optimizations**: My legal-ai-chat-lambda processes requests from API Gateway. Understanding multi-concurrency and Active CPU Billing helps me plan how to manage execution costs and latency when multiple users query the assistant simultaneously.
- **SQS for Document Ingestion**: Legal documents currently land in my fcaj-raw-docs S3 bucket before processing. The SQS session inspired me to decouple this pipeline by inserting a queue between S3 and the processing service. This would allow the system to absorb large batches of documents gracefully without throttling.

This event shifted my perspective from "making the API work" to actively designing a scalable, decoupled, cost-aware serverless architecture.

### Event Experience

#### Learning from Practitioners
Being able to hear directly from engineers who have built large-scale systems — rather than instructors teaching from slides — was genuinely valuable. It provided context for how AWS services behave in the real world, not just in tutorials. 

#### Understanding Architecture Through Benchmarks
The live performance comparisons between Lambda and Docker on EC2/ECS were especially useful. Seeing real numbers made the trade-offs between different compute models much more concrete.

#### Career Motivation
The internship and open-source sessions left me motivated to invest more deliberately in building a visible, public portfolio. Contributing to open source is something I plan to pursue more actively alongside my FCAJ project. 

#### Lessons learned
The core lesson from this event is that building reliable cloud software depends on two things in combination: choosing the right compute model (Lambda) and the right communication model (SQS). Technical mastery of these tools matters, but so does the mindset of continuous learning through real projects and community involvement. This balance is what I want to carry forward as I continue developing my legal RAG assistant.

#### Some event photos
![alt text](88c3aec0-f8ad-4cec-b477-58a85301425c.jpg)
![alt text](d794b338-4c47-4f3d-99f7-32ed97d0792a.jpg)

> Overall, the event not only provided technical knowledge but also helped me reshape my thinking about application design, system modernization, and cross-team collaboration.
