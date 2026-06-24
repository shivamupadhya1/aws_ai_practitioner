# AWS AI Practitioner Practice Question Bank (Exam-Focused)

Created on: 2026-06-24
Use with: AWS_AI_Practitioner_Complete_Study_Plan.md

How to use:
- Attempt without seeing answers first.
- Time target: 75 to 90 seconds per question.
- Mark uncertain questions and review reasoning.

---

## Section A: Service Mapping

1. A team needs a managed foundation model service with minimal infrastructure management. Which AWS service best fits?
A. Amazon EMR
B. Amazon Bedrock
C. Amazon EKS
D. Amazon Athena

2. A call center needs to convert calls to text transcripts for analysis. Best service?
A. Amazon Translate
B. Amazon Rekognition
C. Amazon Transcribe
D. Amazon Polly

3. An app needs to detect sentiment and entities from customer reviews. Best fit?
A. Amazon Textract
B. Amazon Comprehend
C. Amazon Lex
D. Amazon Kendra

4. A business wants OCR extraction from invoices and forms. Best fit?
A. Amazon Textract
B. Amazon SageMaker Studio
C. Amazon Neptune
D. Amazon QuickSight

5. A team needs text to natural speech output. Best fit?
A. Amazon Transcribe
B. Amazon Polly
C. Amazon Lex
D. Amazon Bedrock

---

## Section B: GenAI Concepts

6. Which option usually has lower effort as first step for improving model response quality?
A. Full model pretraining
B. Prompt engineering
C. Building custom GPU cluster
D. Rewriting application in C++

7. RAG primarily helps by:
A. Reducing model size automatically
B. Grounding model output with retrieved context
C. Eliminating need for any prompts
D. Encrypting all model responses

8. Hallucination in GenAI is:
A. Faster inference throughput
B. Model output that sounds correct but is factually wrong
C. Encrypted output
D. Deterministic output

9. Fine-tuning is best described as:
A. Adding policy rules to IAM
B. Additional training on task/domain-specific data
C. Compressing logs in S3
D. Increasing CloudWatch retention

10. Guardrails are used to:
A. Increase disk throughput
B. Apply safety and policy controls to model interactions
C. Replace IAM
D. Replace monitoring

---

## Section C: Security and Governance

11. Which principle should be used for Lambda IAM permissions in AI apps?
A. Broad permissions for faster development
B. Least privilege
C. Full admin for debugging
D. Temporary open access

12. Best place to store sensitive API keys used by AI applications?
A. Source code comments
B. Environment variable in plaintext repo
C. AWS Secrets Manager
D. CloudWatch log events

13. Which service helps with encryption key management?
A. AWS KMS
B. Amazon Route 53
C. AWS Batch
D. AWS Glue DataBrew

14. Which service records API activity for auditing and governance?
A. Amazon CloudFront
B. AWS CloudTrail
C. AWS Device Farm
D. Amazon ElastiCache

15. A company must reduce risk of unsafe AI outputs. Most direct control?
A. Increase EC2 instance size
B. Add guardrails and human review for sensitive flows
C. Disable logging
D. Remove IAM policies

---

## Section D: Cost and Operations

16. Which action most directly balances Lambda performance and cost?
A. Set max timeout always
B. Benchmark memory settings and choose optimal latency/cost point
C. Disable metrics
D. Use only largest memory size

17. For production reliability, which combination is strongest?
A. Retries + DLQ + idempotency
B. Large timeout only
C. More dashboards only
D. Disable retries

18. Which metric indicates Lambda requests were blocked due to limits?
A. Invocations
B. Duration
C. Throttles
D. IteratorAge

19. Which alarm is most critical for async failure handling?
A. CPU Utilization
B. DLQ message count
C. Disk burst balance
D. NAT gateway packets

20. In exam scenarios, if two options are valid, AWS usually prefers:
A. Highest custom complexity
B. Managed service with lower operational overhead
C. Manual server setup
D. On-prem only solution

---

## Section E: Scenario-Based

21. A team needs quick internal chatbot using enterprise docs with minimal ML ops. Best approach?
A. Train custom LLM from scratch
B. Build RAG-based solution using managed AWS GenAI services
C. Build custom Kubernetes inference stack
D. Use only EC2 scripts

22. A model output is inconsistent and occasionally incorrect for factual queries. Best first mitigation?
A. Remove prompts
B. Add retrieval grounding and clear prompt constraints
C. Disable logs
D. Increase VPC subnets

23. A regulated workload requires traceability for all API actions and strong access controls. Best combination?
A. CloudTrail + IAM least privilege + KMS
B. Route 53 + S3 static website
C. CloudFront + ElastiCache
D. SNS + SQS only

24. A company wants to pilot AI quickly with low upfront effort and scalable managed infrastructure. Best strategy?
A. Build all custom infra manually
B. Start with managed services and iterate with usage patterns
C. Start by buying dedicated hardware
D. Delay governance setup

25. A team sees growing Lambda throttles after adoption. Best first steps?
A. Ignore; throttles are normal
B. Review concurrency settings and traffic patterns; apply reserved/provisioned where needed
C. Remove alarms
D. Disable retries

---

## Answers and Explanations

1) B - Bedrock is managed FM platform.
2) C - Transcribe is speech-to-text.
3) B - Comprehend is for NLP analytics.
4) A - Textract extracts forms/tables/text from docs.
5) B - Polly is text-to-speech.
6) B - Prompt engineering is lowest-effort first improvement.
7) B - RAG grounds output with retrieved data.
8) B - Hallucination is confident incorrect content.
9) B - Fine-tuning is additional model training on domain/task data.
10) B - Guardrails enforce safety and policy boundaries.
11) B - Least privilege is core security best practice.
12) C - Secrets Manager is correct managed option.
13) A - KMS manages encryption keys.
14) B - CloudTrail captures API activity.
15) B - Safety controls + human oversight for high-risk outputs.
16) B - Memory benchmarking gives best perf/cost balance.
17) A - Reliability pattern for async/event-driven flows.
18) C - Throttles indicate blocked invocations.
19) B - DLQ count directly shows failed message accumulation.
20) B - Exam often favors managed, simpler operations.
21) B - Managed RAG approach fits speed + low ops.
22) B - Grounding + prompt constraints are first mitigation.
23) A - Combined controls satisfy audit and security requirements.
24) B - Managed-first is practical, scalable, low ops.
25) B - Concurrency tuning is first corrective action.

---

## Scoring Guide

- 22 to 25: Strong exam readiness
- 18 to 21: Good, but revise weak domains
- 14 to 17: Medium risk, more practice needed
- < 14: Rebuild fundamentals and service mapping

Next action after each attempt:
- List wrong answers by domain
- Revise only those topics for 45 minutes
- Retake mixed set after 24 hours
