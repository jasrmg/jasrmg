<div align="center">

# Jeff Sarmago

**DevOps & Cloud Engineer**

Azure Pipelines · Terraform · Cebu, Philippines

[Portfolio](https://jasrmg-dev.vercel.app) · [LinkedIn](https://www.linkedin.com/in/jeff-alain-sarmago-b22752396) · [Email](mailto:your.jasrmg.dev@gmail.com)

</div>

```console
$ whoami
Jeff Sarmago · Junior DevOps Engineer @ RAFI Microfinance

$ cat now.txt
shared azure pipeline templates for .net, flutter, next.js, react, and react native
terraform for azure web apps, apis, functions, and databases
secrets moving out of yaml and into key vault

$ cat next.txt
az-104   # az-900 already done
```

I work on the path from commit to release. A new app plugs into a shared Azure Pipelines template instead of growing its own YAML. Terraform provisions the Azure resources behind it. SonarCloud and the test suites run on that same path, and those checks are moving earlier.

Android builds go to QA through Firebase App Distribution, with Google Play as an opt-in. iOS builds go to TestFlight.

```mermaid
flowchart LR
  tf["Terraform plan<br/>opt-in"] --> build

  subgraph build["Build"]
    direction TB
    ver["Calculate version<br/>GitVersion"] --> compile["Build per language<br/>.NET · Flutter · Next.js<br/>React · React Native"]
  end

  subgraph test["Test"]
    direction TB
    unit["Unit and integration tests"]
    sonar["SonarCloud scan<br/>quality gate"]
  end

  subgraph deploy["Deploy"]
    direction TB
    azure["Azure<br/>Web · API + APIM<br/>Functions · SQL"]
    android["Android<br/>Firebase App Distribution<br/>Google Play opt-in"]
    ios["iOS<br/>TestFlight"]
  end

  release["Release<br/>git tag vX.Y.Z<br/>CI runs only"]

  build --> test --> deploy --> release
```

Each app turns on only the stages it needs. A failed SonarCloud quality gate stops the run before Deploy.

| | |
| :--- | :--- |
| **22** projects on the shared templates | **25** template pull requests merged |
| **300+** pipeline commits | **AZ-900** Azure Fundamentals |

That pipeline work lives in private Azure Repos. The public projects are below.

## Toolbox

**Delivery**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F3702A?style=flat-square&logo=sonarcloud&logoColor=white)

**What those pipelines ship**

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

Also in daily use: Azure Pipelines YAML, Azure Container Registry, Azure Functions, Azure SQL, API Management, Key Vault, and Git.

## Selected work

**Shared pipeline templates** · RAFI Microfinance · 2026

One template set covers .NET, Flutter, Next.js, React, and React Native. Docker is opt-in, so a service can be containerized without a forked pipeline. Flutter and .NET tests publish coverage back to Azure DevOps. A function-app restart race that was returning 503s got fixed in the deploy step.

**[Flowtify](https://github.com/jasrmg/Flowtify)** · lead developer · 2024 · [live](https://flowtify-ph.vercel.app)

Residents file a flood report with a photo and a location. Admins verify the queue before it becomes an alert. Next.js, Firebase, and Cloudinary, deployed on Vercel.

**SmartPort** · lead developer, capstone · 2025

Port operations and shipment tracking on Django and MySQL. Reviewers scored functionality 4.26/5, reliability 4.21/5, and operational efficiency 4.24/5.

## Right now

- AZ-104, after AZ-900
- Quality gates before the deploy stage
- Pipeline secrets in variable groups and Key Vault

## Background

BS Information Technology, Cum Laude · Programmer of the Year
Cebu, Philippines · open to DevOps, cloud, and SRE roles, here or remote

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jeff-alain-sarmago-b22752396)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white)](https://jasrmg-dev.vercel.app)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:your.jasrmg.dev@gmail.com)

</div>
