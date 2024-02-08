pep8speaks is hoping to participate in GSoC 2024 under the Python Software Foundation umbrella. We won't know if we've been accepted until February 2024. You can [view the GSoC 2024 dates and deadlines on Google's page](https://developers.google.com/open-source/gsoc/timeline) This issue will be updated with more info as we know it.

# About pep8speaks
pep8speaks is an open-source project aimed at enhancing code quality and style adherence in Python projects. It focuses on automating the enforcement of PEP 8, the Python Enhancement Proposal that outlines the style guide for Python code.

## Key Features
1. **Code Style Feedback:** pep8speaks provides automated feedback on code style issues, helping developers adhere to PEP 8 guidelines.
2. **GitHub Integration:** The tool seamlessly integrates with GitHub, offering real-time analysis and feedback directly within pull requests and commits.
3. **Customizable Configuration:** Users can configure the tool to suit their project's specific requirements and coding standards.
4. **Collaborative Development:** Facilitates collaborative development by encouraging a consistent and clean code style across the entire codebase.
5. **Continuous Integration Support:** Integration with continuous integration systems ensures that code style checks are performed as part of the development pipeline.

## How It Works
- Developers push their code changes to GitHub.
- pep8speaks automatically analyzes the code against PEP 8 standards.
- Detailed feedback is provided within the GitHub interface, highlighting areas that need attention.
- Developers can address the issues directly, promoting a streamlined code review process.

# Dates:

* Organizations apply usually circa February. We won't know for sure if we're in until after applications close. We'll be listed as part of the "Python Software Foundation"

# Getting started:

It can be really overwhelming figuring out how to start a new project, so here are some steps we recommend:

# Contact
1. Ask about the GSoC tagged issues!
2. We have a [chat server on Matrix](https://matrix.to/#/#pep8-speaks:matrix.org). That allows for "live" chat but no one's actually sitting there 24/7 so you should expect to post your question and get an answer hours later when someone sees it.

# Project ideas:

Here is a list of projects we think are interesting and can be managed within the timeframe of the Google Summer of Code

## 1. Extend pep8speaks Usage to GitLab

The goal of this project is to extend the functionality of pep8speaks, a Python code-style enforcement tool, to seamlessly integrate with GitLab repositories. Currently tailored for GitHub, this enhancement aims to empower developers using GitLab with automated code-style feedback directly within merge requests and commits.

Proposed Changes:

* **GitLab Integration:** Implement robust support for GitLab 
* **Configuration for GitLab:** Introduce customizable options for GitLab to adapt to project requirements and coding standards.

Why it's Important:

- **Platform Diversity:** Extend pep8speaks to GitLab, accommodating different version control platform preferences.

- **Unified Code Style:** Promote a consistent code style experience across GitHub and GitLab, fostering collaboration and enhancing overall development workflows.


Related issues are: [#221](https://github.com/pep8speaks-org/pep8speaks/issues/221)

* Skills: Shell, Python, familiarity with [flask](https://flask.palletsprojects.com/en/3.0.x/), [pep8 style guide](https://peps.python.org/pep-0008/) and GitLab API for integration are highly beneficial.
* Difficulty: Hard
* Project length: 350 hour
* Potential mentors: Kanishk Pachauri ([@Mr-Sunglasses](https://github.com/Mr-Sunglasses)), Tushar Gupta ([@tushar5526](https://github.com/tushar5526))

## 2. Extend Support for Ruff Python Linter and `pyproject.toml` Configuration

We propose enhancing pep8speaks by extending its support for the Ruff Python linter and introducing the capability to write configuration to the `pyproject.toml` file. This addition aims to provide users with the flexibility to utilize Ruff for code analysis and store project-specific configuration in the modern `pyproject.toml` format.

Proposed Changes
1. **Ruff Python Linter Integration:** Incorporate support for the Ruff Python linter, enabling users to benefit from its advanced code analysis features within the pep8speaks framework.
2. **pyproject.toml Configuration:** Implement the ability to write configuration options to the `pyproject.toml` file, allowing users to manage project-specific settings in a centralized and standardized manner.

Why It's Important
- **Linter Diversity:** Introducing support for Ruff expands the options available to developers, allowing them to choose the linter that best suits their needs.
- **Modern Configuration Format:** Writing configuration to `pyproject.toml` aligns with modern Python project practices, enhancing maintainability and consistency.

Related issues are: [#222](https://github.com/pep8speaks-org/pep8speaks/issues/222) [#121](https://github.com/pep8speaks-org/pep8speaks/issues/121)

* Skills: Shell, Python, familiarity with [flask](https://flask.palletsprojects.com/en/3.0.x/), [pep8 style guide](https://peps.python.org/pep-0008/) and Ruff API for integration and Config Management are highly beneficial.
* Difficulty: Medium
* Project length: 350 hour
* Potential mentors: Kanishk Pachauri ([@Mr-Sunglasses](https://github.com/Mr-Sunglasses)), Tushar Gupta ([@tushar5526](https://github.com/tushar5526)), Akshat Sharma ([@akshatcoder-hash](https://github.com/akshatcoder-hash))

## 3. pep8speaks Website Enhancement and Configuration Editor

We propose enhancing the pep8speaks website to improve its overall design and functionality. Additionally, we aim to introduce a simple configuration editor on the website, allowing users to quickly add and customize all the sections of the configuration needed for their projects.

Proposed Changes
1. **Website Enhancement:** Improve the user interface, navigation, and overall design of the pep8speaks website for a more modern and user-friendly experience.
2. **Simple Configuration Editor:** Implement a straightforward configuration editor on the website. This editor should provide an easy-to-use interface for users to add and customize various sections of the configuration for their specific projects.

Why It's Important
- **User-Friendly Configuration:** The addition of a simple configuration editor streamlines the process, making it more accessible for users to customize configurations without the need for extensive technical knowledge.
- **Enhanced Website Experience:** Improving the website design and functionality contributes to a positive overall user experience and encourages greater engagement with the pep8speaks tool.

Related issues are: [#2](https://github.com/pep8speaks-org/pep8speaks.org/issues/2) [#3](https://github.com/pep8speaks-org/pep8speaks.org/issues/3) [#5](https://github.com/pep8speaks-org/pep8speaks.org/issues/5)

* Skills: HTML, CSS, Javascript, React, Python, [pep8 style guide](https://peps.python.org/pep-0008/), and Config Management are highly beneficial.
* Difficulty: Easy
* Project length: 150 hour
* Potential mentors: Kanishk Pachauri ([@Mr-Sunglasses](https://github.com/Mr-Sunglasses)), Tushar Gupta ([@tushar5526](https://github.com/tushar5526))

***

We welcome all additional proposals, or ideas. Contact the [suborg-admin here](mailto:itskanishkp.py@gmail.com).
