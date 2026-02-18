Engineering MLOps is a practical guide to designing, deploying, and maintaining machine learning systems in production using modern MLOps principles.

It bridges the gap between:

✅ Data Science

✅ Software Engineering

✅ DevOps

✅ Production AI Systems


📚 What You’ll Learn

1️⃣ Data Governance & Pipelines

Data validation

Versioning datasets

Feature engineering workflows

Secure ML data handling

2️⃣ ML Pipelines

Training pipelines

Validation pipelines

Automated retraining

Experiment tracking

3️⃣ CI/CD for ML

Continuous Integration for ML models

Continuous Deployment of ML APIs

Infrastructure as Code (IaC)

Automated model testing

4️⃣ Deployment Architecture

Microservices for ML

API-based inference services

Azure ML deployment (as seen in your example code)

Production vs test environments

Example from the book:

ws = Workspace.from_config()

model1 = Model(ws, 'support-vector-classifier')

model2 = Model(ws, 'scaler')

service = Model.deploy(workspace=ws,
                       name='weatherprediction',
                       models=[model1, model2],
                       inference_config=inference_config,
                       deployment_config=aciconfig)

service.wait_for_deployment(show_output=True)



This demonstrates:

Model registry usage

Deployment as a web service

Production inference setup

👨‍💻 Target Audience


Data Scientists moving to production

ML Engineers

DevOps Engineers

Backend Engineers working with ML

Tech Leaders implementing AI strategy

Basic ML knowledge is recommended.

🖥️ Software & Hardware Requirements

To run all chapters (1–10), you typically need:

Software

Python 3.8+

Azure ML SDK

Docker

Git

VS Code or PyCharm

CI/CD tools (GitHub Actions / Azure DevOps)

Cloud subscription (Azure)

Hardware

8GB+ RAM recommended

GPU optional but useful for DL workloads

Prem Prakash Dhakal is:

Senior Data Scientist and AI Engineer at Datacraft

Tech Lead and Senior .NET Developer at Datacraft

AI/ML/DL Engineer at Datacraft

12+ years industry experience

Microsoft Certified (MCSA, MCSE)

He strongly believes:

“The best way to learn is to teach.”

His work bridges research and industry, focusing on:

AI

ML

Deep Learning

NLP

Big Data

MLOps



### Software and Hardware List

| Chapter  | Software required                                                    | OS required                        |
| -------- | ---------------------------------------------------------------------| -----------------------------------|
| 1-13     | Python, Git, Microsoft Azure, Azure ML Service, MLFlow, Azure DevOps | Windows, Mac OS X, and Linux (Any) |
| 8        | Docker, Fast API                                                     | Windows, Mac OS X, and Linux (Any) |
| 9        | Locust.io                                                            | Windows, Mac OS X, and Linux (Any) |
| 10       | Kubernetes                                                           | Windows, Mac OS X, and Linux (Any) |

