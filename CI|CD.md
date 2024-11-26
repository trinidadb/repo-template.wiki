# Introduction

## What are CI/CD?
[Continuous integration (CI)](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions) is a software practice that requires frequently committing code to a shared repository. Committing code more often detects errors sooner and reduces the amount of code a developer needs to debug when finding the source of an error. Frequent code updates also make it easier to merge changes from different members of a software development team. This is great for developers, who can spend more time writing code and less time debugging errors or resolving merge conflicts.

When you commit code to your repository, you can continuously build and test the code to make sure that the commit doesn't introduce errors. Your tests can include code linters (which check style formatting), security checks, code coverage, functional tests, and other custom checks.

In summary, CI tools allow software developers to automate the process of integrating code changes from multiple team members into a shared repository. This helps them maintain code quality, prevent bugs and errors as well as make sure that the integrated code remains as functional and compatible as expected.

Building and testing your code requires a server. You can build and test updates locally before pushing code to a repository, or you can use a CI server that checks for new code commits in a repository.

On the other hand, [continuous deployment (CD)](https://docs.github.com/en/actions/about-github-actions/about-continuous-deployment-with-github-actions) tools allow teams to automate the process of deploying changes to source code in different environments, such as staging and production once they have passed through the continuous integration (CI) phase. What’s more, they provide a smooth and well-managed process of deployment, thereby minimizing the chances of introducing bugs or breaking changes into the live environment.

**GitHub Actions** and **Jenkins** are two of the most critical CI\CD platforms an organization can opt for. The team chose GitHub Actions for its simplicity, direct integration with GitHub repositories, and minimal setup time, making it ideal for smaller teams without prior CI/CD pipelines. Unlike Jenkins, which requires server installation, ongoing maintenance, and expertise to configure, GitHub Actions provides a seamless experience with less overhead, allowing the team to quickly implement workflows without the complexity of managing infrastructure. As the team doesn't require advanced or complex pipelines, GitHub Actions was the most efficient, straightforward, and practical solution.

<div align="center">
  <a href="https://github.com/user-attachments/assets/90e3608a-91b0-48c5-9889-de32af3b5c2e">
    <img src="https://github.com/user-attachments/assets/90e3608a-91b0-48c5-9889-de32af3b5c2e" alt="image" width="750" />
  </a>
  <br />
  <em style="color: #a9a9a9;">Pros and Cons of GitHub Actions</em>
</div>

## Github Actions

GitHub Actions is a GitHub integrated automation platform that allows teams to automate workflows, like building, testing, and deploying code directly from GitHub’s private or public repositories. It uses YAML-based configuration files, making it straightforward to implement. There is also a marketplace with reusable actions that simplifies the setup of common tasks.

It can connect all the tools to automate each step of the software development workflow using pre-built or custom actions to automate tasks. You can configure your CI/CD workflows to run when a GitHub event occurs (for example, when new code is pushed to your repository), on a set schedule, or when an external event occurs using the repository dispatch webhook.

Workflows can run on GitHub-hosted virtual machines, or on machines that you host yourself. GitHub offers you runners, which are Github-owned servers that may run Linux, Mac OS X, or Windows, and provide you with a workspace where you can develop, test, and publish your apps.

GitHub runs your CI tests and provides the results of each test in the pull request, so you can see whether the change in your branch introduces an error. When all CI tests in a workflow pass, the changes you pushed are ready to be reviewed by a team member or merged. When a test fails, one of your changes may have caused the failure.

GitHub Actions provides features that give you more control over deployments. For example, you can use environments to require approval for a job to proceed, restrict which branches can trigger a workflow, or limit access to secret variables. You can use concurrency to limit your CD pipeline to a maximum of one in-progress deployment and one pending deployment.

GitHub Actions workflows contain one or more jobs that can run in sequential order or in parallel. Each job will run inside its own virtual machine runner, or inside a container, and has one or more steps that either run a script that you define or run an action, which is a reusable extension that can simplify your workflow.

<div align="center">
  <a href="https://github.com/user-attachments/assets/2976aaaf-d415-4535-a3c9-ab3767304e18">
    <img src="https://github.com/user-attachments/assets/2976aaaf-d415-4535-a3c9-ab3767304e18" alt="image" height="250" />
  </a>
  <br />
  <em style="color: #a9a9a9;">Diagram of a GitHub Action Workflow</em>
</div>

For more information about workflows, events, jobs actions, and runners click [here](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions).

Refer to [this guide](https://docs.github.com/en/actions/writing-workflows/quickstart) to learn how to write and view workflows.

# Implementation of CI pipeline

During the development of the CI pipelines, efforts were made to address key aspects of quality and security, such as automating vulnerability scanning, implementing linting, and enabling the execution of unit tests. **These processes were configured for Python and Terraform. However, if additional languages are introduced in the future, it will be necessary to extend these checks** to ensure consistent standards. To complement this setup, Dependabot was also integrated to automatically keep dependency versions in the repository up to date

When developing your CI pipelines keep in mind that there's a compromise between code coverage and execution time.

## Security, and Vulnerability Scanning

We do this to try and make sure our code doesn't contain any security issues such as secret values, possible SQL injection routes, etc.

The tools used were:

* **SonarQube** is an open-source platform designed to assess and manage code quality. Its primary purpose is to analyze static code and provide developers with actionable insights to improve the quality of their codebase. SonarQube helps in identifying issues related to bugs, vulnerabilities, and code smells. It offers a comprehensive range of rules that cover various programming languages.
* **CodeQL**, developed by GitHub, is a powerful code analysis engine that allows developers to query code using the QL language. It provides semantic code analysis capabilities, allowing developers to effectively identify code vulnerabilities, bugs, and security threats. CodeQL analyzes code at a deeper level, considering the whole codebase and its intricate dependencies. This enables it to discover vulnerabilities that may not be apparent through static code analysis alone. However, it has limited language support compared to SonarQube.
* **Bandit** is a tool designed to find common security issues in Python code. To do this Bandit processes each file, builds an AST from it, and runs appropriate plugins against the AST nodes.
* **Trivy** is a comprehensive open-source vulnerability scanner that can detect security issues in various platforms, languages, and configuration files. Trivy is written in the Go programming language and targets container images, VMs, filesystems, GitHub repositories, and Kubernetes and Amazon Web Services deployments. The tool can be used to detect known vulnerabilities (CVEs), generate SBOMs, analyze licenses, and scan for misconfigurations and exposed secrets. One of its functions is detecting infrastructure as code (IaC) issues and misconfigurations. In this repo, it was used to scan Terraform files.
* **Checkov** is a static code analysis tool for infrastructure as code (IaC) and also a software composition analysis (SCA) tool for images and open-source packages. 

As there is no expert in IaC on the team, it was decided to use two scanning tools for the Terraform code.

### SARIF report generation

Most of these tools support the generation of vulnerability reports in SARIF(Static Analysis Results Interchange Format) instead of JSON or other languages. Using SARIF offers several advantages, especially when integrating with GitHub’s security features.

SARIF is a standardized format for static analysis tools, adopted by GitHub to improve interoperability between various security and code quality tools. This format is optimized for presenting static analysis results, including code scanning, vulnerability reports, and configuration misconfigurations, in a structured and detailed way. JSON formats can vary widely across tools, lacking the standardized structure that SARIF provides, which might make it harder to parse and integrate into automated workflows or dashboards.

SARIF is natively supported by GitHub and integrates directly with the Security tab in the repository. This allows vulnerabilities to appear within GitHub’s Code Scanning Alerts, providing a centralized view where you can track and manage issues over time. When uploaded in SARIF, the vulnerabilities and misconfigurations are displayed with detailed annotations directly in the GitHub UI, highlighting affected lines of code and linking them to specific security issues.

To export the SARIF report generated in a workflow to the GitHub "Security" --> "Code Scanning" tab, you can do it the following [way](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github):

```shell
...
      - name: Upload scan results to GitHub Security tab
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: my-scan-results.sarif
```

## Linting

Linters are programs that advise about code quality and style by displaying warnings and errors. There are different linters, for different programming languages. You can reference [this guide](https://trunk.io/learn/comparing-ruff-flake8-and-pylint-linting-speed) to see a comparison between the main Python linters. In this repository it is used **Flake8**, however, using **Pylint** is also an option. For the most part, Python linters verify against [PEP8](https://www.python.org/dev/peps/pep-0008/), the "official" Python style.

## Automated Testing

Automated tests are performed by a machine that executes a test script that was written in advance. These tests can vary in complexity, from checking a single method in a class to making sure that performing a sequence of complex actions in the UI leads to the same results. It's much more robust and reliable than manual tests – but the quality of your automated tests depends on how well your test scripts have been written.

Click [here](https://www.atlassian.com/continuous-delivery/software-testing/types-of-software-testing) to see a very complete guide of the different types of tests that exist.

**Pytest** is used in this repo to run unit tests (if present).

# Implementation of CD pipeline

The CD pipelines in this repository are less standardized compared to CI pipelines. This is because CD heavily depends on the framework or infrastructure being deployed to. A typical example might involve deploying the project using Terraform to a cloud service. Or performing the initial deployment to the cloud locally, and every time the app code is updated and pushed to the default branch, it is then automatically deployed to the cloud.

GitHub provides robust tools for creating and managing environments and automating deployments across them. It allows you to define different deployment rules, permissions, and security measures for each environment, ensuring tailored control over the deployment processes.

Additionally, variables and secrets can be configured for each environment, further enabling flexible and secure deployment workflows.

If you click [here](https://blog.cortanadesign.com.au/2023/04/06/what-you-can-and-cannot-do-with-github-environment-secrets-and-variables/) you can check different ways in which code can be deployed to environments.

For official documentation about environments and how to manage them click [here](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment).

# Usefull information

## Checkout action

It's one of the most used actions, you will probably find it in almost all workflows. This is an action that checks out your repository onto the runner, allowing you to run scripts or other actions against your code (such as build and test tools). You should use the checkout action any time your workflow will use the repository's code.

It automatically checks out the branch associated with the event that triggered the workflow unless otherwise specified. For example, when a workflow is triggered by a pull request event (like on: pull_request), GitHub Actions automatically checks out the pull request branch by default when actions/checkout is used without specifying a branch. This is because GitHub Actions sets the `GITHUB_REF` environment variable to the pull request branch reference (e.g., `refs/pull/<PR-number>/merge`) when the event is a pull request. The `actions/checkout@v4` action reads from this environment variable by default.

## Enabling/Disabling workflows
To learn how to enable/disable a workflow click [here](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow).

## Artifacts VS Dependency Caching
[Artifacts](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow) and [caching](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows) are similar because they provide the ability to store files on GitHub, but each feature offers different use cases and cannot be used interchangeably.
* Use caching when you want to reuse files that don't change often between jobs or workflow runs, such as building dependencies from a package management system.
* Use artifacts when you want to save files produced by a job to view after a workflow run has ended, such as built binaries or build logs.

By caching dependencies and other frequently reused files, you can significantly reduce the time our workflows take to run.

The two main parameters used to define a cache are:
* _key_: Required The key created when saving a cache and the key used to search for a cache. It can be any combination of variables, context values, static strings, and functions. 
* _path_: Required The path(s) on the runner to cache or restore. Example for npm dependencies: path: we specify the cache location (~/.npm) where npm stores the downloaded modules.

## Sonarqube configuration for CI

To use SonarQube there are certain existing prerequisites. Before you begin, you need to make sure that you have a SonarQube account or an instance of SonarQube running on your local machine or on a remote server.

1. Navigate to SonarQube in your web browser and logging with your admin credentials.
1. Click on "Administrator icon → My Account→ Security → Generate" to generate a token for your project. Save this token
1. Create a new project in SonarQube.
1. Go to GitHub and add the SonarQube token as a Secret.
1. Configure Github Actions to reference it.

For a complete guide click [here](https://medium.com/@s.mehrotrasahil/integrate-sonarqube-in-github-actions-d89eafc7fd69)




