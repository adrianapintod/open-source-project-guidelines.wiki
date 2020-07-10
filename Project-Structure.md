Before starting the development of a software project it is recommended to have a clear idea in mind of the scope, the functionality, and the none functional requirements to bring value to the users. This requires to decide beforehand the target audience, the architecture of the project, and the design from a software engineering perspective. 

Based on these decisions you might face questions regarding how to develop the codebase and how to ensure that the participation of contributors will not create a chaotic development and release lifecycles. Let's remember one of the most famous acronyms for software engineering: SOLID which is a well-documented set of practices that will enhance the way to develop, the way to test, and the way to create a maintainable, extensible codebase. The first letter of this acronym focuses on the single responsibility and separation of concerns providing guidelines on how to identify different concerns and maintaining the software without breaking the functionality of the final product. If the project deals with multiple concerns then you need to ask yourself how are you going to expect the contributors to collaborate on the delivery of new features and fixes in the project.

There are two options to deal with the separation of concerns on the project structure: To use a single repository or to use multiple repositories. Let's dive in these two options:

## Single repository

Multiple concerns in a single repository can be easily implemented with the use of orphan branches for different application components, each one with its own development and release lifecycles. The main advantage of doing this is to have a single point of entry for contributors to work and access documentation, features, issues, etc. Although one of the biggest concerns of using this strategy is how to deal with CI/CD and DevOps best practices, as well as the obscurity of the branches within the global repository, as it will not be as straightforward as working directly on the master and development branches. Instead, contributors will have to check out each component orphan branch separately and start working from that premise. The other option is to have each component in separate folders, but this will affect the release lifecycle as it will be harder to maintain several versions of them.


## Multiple repositories

Each different concern of the application lives in its own repository maintaining a different release and development lifecycles. This approach can be easily seen in projects such as the Corona-Warn-App but implies that contributors have to clone each repository separately and issues and documentation are maintained separately as well, opening the door for duplication of topics and difficulting follow-ups when the same issue is created in different repositories. This strategy simplifies the implementation of CI/CD and DevOps best practices and gives a transparent way to contribute to each of the components of the overall project but fragments the team and the organization.

An example on how to manage different concerns in a single repository can be seen [here](https://github.com/adrianapintod/open-source-project-guidelines/blob/master/CONTRIBUTION.md#project-structure)


# Common folders and parts of a software project

Every software codebase should contain the following elements: source code, tools to build and release, CI/CD implementation, automated tests, tools for local development, and technical documentation on how to develop in a local environment. This is essential to easily onboard newcomers on what could be a complex software project. This also helps to maintain high-quality standards on the codebase avoiding chaos when dealing with multiple contributors. 

The maintainers of the repository should enforce best coding practices, strong code reviews and enhancements of testing suites and testing scenarios, supporting themselves with tools useful for static code analysis, and coverage reports. Some of these tools are listed in this [article](https://github.com/adrianapintod/open-source-project-guidelines/wiki/Development-tools).

All of this will help o create a maintainable and extensible project that will help you with the goal of providing value to the users and contributors while leveraging open source and best practices.
