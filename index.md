---
layout: default
---

# SARIF-compatible Tools

### Last updated: {{ 'now' | date: "%Y-%m-%d" }}

SARIF is the industry standard for static analysis interoperability.
Supporting SARIF is specifically useful for:

- GitHub Code Scanning: Integrating results into the "Security"
  tab of a GitHub repository.
- IDE Integration: Loading analysis results into IDEs (like VS Code)
  that support SARIF viewers.
- CI/CD Pipelines: Standardizing reports across multiple different
  analysis tools.

## Frequently Asked Questions

**What is SARIF?**

SARIF, the Static Analysis Results Interchange Format,
is a standard, JSON-based format for the output of static
analysis tools. It has been [approved](https://www.oasis-open.org/news/announcements/static-analysis-results-interchange-format-sarif-v2-1-0-is-approved-as-an-oasis-s) as an [OASIS](https://www.oasis-open.org/) standard.

SARIF is a rich format intended to meet the needs of sophisticated
tools, while still being practical for use by simpler tools.
Because it would be impractical to support every feature of every
tool, SARIF provides an extensibility mechanism to allow tool
authors to store custom data that the SARIF format doesn't
directly represent.

**Why SARIF?**

Historically, every static analysis tool has defined its
own output format. These formats are frequently based on
standard file formats such as XML or JSON, but beyond that,
they have little in common &mdash; or at least, not enough
to make it feasible for automated systems to consume all
the different formats that exist.

This matters because engineering teams, especially large ones, can
use dozens of tools. The multiplicity of output formats leads to
many problems:

- Users have to learn to read each tool's output format.
- There is no common way to view and interact with the tool
  outputs in the user's development environment
  (for example, in Visual Studio, VS Code, or Eclipse).
- There is no common way to convert the tool outputs into
  bugs in an issue-tracking system such as GitHub or Azure DevOps.
- There is no common way to generate metrics (for example,
  how many bugs exist in each program component).

That's where SARIF comes in. By providing a common tool output
format, SARIF reduces the learning burden on users, and makes it
possible to create common tooling for all tools: viewers, bug
filers, metrics calculators, _etc._.

## Tools supporting SARIF format

| Software | Description | Date / Version Supported |
|:-|:-|:-|
| [Bandit](https://github.com/PyCQA/bandit) | A tool designed to find common security issues in Python code | [1.7.8](https://bandit.readthedocs.io/en/latest/formatters/sarif.html) |
| [BinSkim](https://github.com/Microsoft/binskim) | Binary static analysis tool that provides security and correctness results for Windows Portable Executable and Unix ELF binary formats | [Documentation](https://github.com/Microsoft/binskim) |
| [cfn-lint](]https://github.com/aws-cloudformation/cfn-lint) | CloudFormation Linter | [2021-11-02 / 0.55.0](https://github.com/aws-cloudformation/cfn-lint/releases/tag/v0.55.0) |
| [cppcheck](https://sourceforge.net/projects/cppcheck/) | Static analysis of C/C++ code | [2024-10-27 / 2.16.0](https://sourceforge.net/p/cppcheck/news/2024/10/cppcheck-2160/) |
| [CASR](https://github.com/ispras/casr) | Collect crash (or UndefinedBehaviorSanitizer error) reports, triage, and estimate severity | [2023-08-23 / 2.8.0](https://github.com/ispras/casr/releases/tag/v2.8.0) |
| [CMake](https://github.com/Kitware/CMake) | CMake is a cross-platform, open-source build system generator | [4.0](https://cmake.org/cmake/help/v4.0/variable/CMAKE_EXPORT_SARIF.html) |
| [CodeQL](https://codeql.github.com/) | Static analyzer | [Documentation](https://docs.github.com/en/code-security/codeql-cli/using-the-advanced-functionality-of-the-codeql-cli/sarif-output) |
| [emmylua-analyzer-rust](https://github.com/EmmyLuaLs/emmylua-analyzer-rust) | EmmyLua Analyzer Rust | [0.14.0](https://github.com/EmmyLuaLs/emmylua-analyzer-rust/releases/tag/0.14.0)
| [FlawFinder](https://github.com/david-a-wheeler/flawfinder) | Static analysis tool for finding vulnerabilities in C/C++ source code | |
| [Frama-C](https://frama-c.com/) | An open-source extensible and collaborative platform dedicated to source-code analysis of C software | [25.0](https://frama-c.com/html/changelog.html) |
| [gosec](https://securego.io/) | Go security checker | [2.23.0](https://github.com/securego/gosec/releases/tag/v2.23.0) |
| [GCC](https://gcc.gnu.org/) | GCC, the GNU Compiler Collection | [ 2023-04-26 / 13.1](https://gcc.gnu.org/gcc-13/changes.html) |
| [GitLeaks](https://github.com/gitleaks/gitleaks) | Find secrets with Gitleaks | |
| [Infer](http://fbinfer.com/) | A static analyzer for Java, C, C++, and Objective-C | [2021-11-21](https://github.com/facebook/infer/commit/9ec6cef8d1f48462919eff3e6758bb6a4f9a230e) |
| [Mull](https://mull-project.com/) | Fault injection for C and C++ | [0.32.0](https://github.com/mull-project/mull/releases/tag/0.32.0) |
| [njsscan](https://github.com/ajinabraham/njsscan) | Semantic-aware SAST tool that can find insecure code patterns in your Node.js applications | [202-11-16 / 0.1.7](https://github.com/ajinabraham/njsscan/releases/tag/0.1.7) |
| [PVS Studio](https://pvs-studio.com/en/pvs-studio/) | Static analyzer on guard of code quality, security (SAST), and code safety | [Documentation](https://pvs-studio.com/en/docs/manual/0038/) |
| [SemGrep](https://semgrep.dev/) | Code Security for Builders | [Documentation](https://semgrep.dev/docs/cli-reference) |
| [SpotBugs](https://spotbugs.github.io/) | SpotBugs is a program which uses static analysis to look for bugs in Java code | [2020-07-30 / 4.1.0](https://github.com/spotbugs/spotbugs/blob/master/CHANGELOG.md#410---2020-07-30) |
| [Svace](https://www.ispras.ru/technologies/svace/) | Static analyzer | [Documentation](https://svacer.ispras.ru/mediawiki/index.php?title=Help:Sarif) |
| [Trivy](https://github.com/aquasecurity/trivy) | Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more | [2024-07-01 / 0.53.0](https://github.com/aquasecurity/trivy/blob/main/CHANGELOG.md#0530-2024-07-01) |

## Services supported SARIF

| Github | A proprietary developer platform that allows developers to create, store, manage, and share their code | [Documentation](https://docs.github.com/en/code-security/reference/code-scanning/sarif-files/sarif-support-for-code-scanning) |
| JetBrains Qodana | An automated code quality platform | [Documentation](https://www.jetbrains.com/help/qodana/qodana-sarif-output.html) |
| OSS-Fuzz | A continuous fuzzing for open source software | [Documentation](https://google.github.io/oss-fuzz/getting-started/continuous-integration/) |
| SonarQube | A platform to integrate into software development workflows, ensuring continuous code quality and code security | [Documentation](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/importing-external-issues/importing-issues-from-sarif-reports/) |
| DefectDojo | A Developer Security Operations (DevSecOps) platform | |

{: rules="groups"}
