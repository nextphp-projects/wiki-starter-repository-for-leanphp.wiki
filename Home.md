# LeanPHP

"The Micro Framework for Agile Startups"

LeanPHP is a micro framework designed for PHP developers who value simplicity and agility in their projects. Unlike larger frameworks, LeanPHP follows the "Download and Use" philosophy, requiring no installation or complex configurations. It runs on any PHP hosting without the need for additional packages or installations, allowing developers to quickly create MVPs. This wiki serves as a comprehensive guide to understanding and using LeanPHP effectively.

### Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Project Architecture](#project-architecture)
   - [Domain Layer](#domain-layer)
   - [Repository Layer](#repository-layer)
   - [Service Layer](#service-layer)
   - [Resource Layer](#resource-layer)
4. [Features](#features)
5. [Comparison with Other Frameworks](#comparison-with-other-frameworks)
6. [Contributing](#contributing)
7. [Resources](#resources)

## Introduction

In the evolving world of technology, PHP developers often find themselves lost among large and complex frameworks. The complexity and setup difficulties of major frameworks like Laravel, Symfony, and Zend can slow down the initial stages of projects. At the same time, minimalist frameworks such as Slim sometimes offer too few features, leaving developers in a bind. This is where LeanPHP comes in.

LeanPHP is a micro framework designed for PHP developers. Unlike larger frameworks, it is built on the philosophy of "Download and Use," meaning it requires no installation or complex configurations. This feature offers all developers, especially startups, the opportunity to get their projects off to a quick start.

## Getting Started

To start using LeanPHP, simply download the framework from the [official website](https://leanphp.io/) and extract it into your project directory. LeanPHP works flawlessly in any PHP hosting environment, allowing you to quickly start developing web applications and APIs.

For detailed installation instructions and examples, refer to the [Installation Guide](installation-guide.md).

## Project Architecture

LeanPHP follows a modular architecture, emphasizing separation of concerns and scalability. The project architecture is based on the following layers:

### Domain Layer

The Domain Layer represents the core business logic and entities of the application. It encapsulates the application's behavior and rules, ensuring a clean separation from external concerns.

### Repository Layer

The Repository Layer provides an abstraction for data persistence and retrieval. It encapsulates the interaction with the data storage, such as databases or external APIs, and allows for easy manipulation of data entities.

### Service Layer

The Service Layer contains the application's business logic and orchestrates interactions between the domain and repository layers. It handles complex operations and ensures that business rules are enforced consistently.

### Resource Layer

The Resource Layer exposes the application's functionality as RESTful APIs. It provides endpoints for clients to interact with the application and facilitates data exchange in a standardized format, such as JSON or XML.

## Features

- Lightweight and minimalist design
- Rapid development with MVC, OOP, and PDO technologies
- Fully integrated core features (error handling, logging, email sending, unittest, JWT token-based authentication and authorization, autoloader)
- RESTful backend without the need for a view layer
- Simple routing and configuration
- Ready-to-use user management (login, register, forgot password, profile management ...)
- Basic frontend for user management without using npm or any frontend framework
- Flexible structure adaptable to various project requirements
- Ideal for agile startups and rapid prototyping
- Seamless integration with PHP hosting environments
- Entire source code is in kilobytes, ensuring minimal footprint and high performance

## Comparison with Other Frameworks

| Feature                    | LeanPHP                | Laravel               | Symfony               | Slim                  |
|----------------------------|------------------------|-----------------------|-----------------------|-----------------------|
| Setup Time                 | Instant                | Moderate              | Long                  | Instant               |
| Complexity                 | Very Low               | Moderate              | High                  | Low                   |
| Built-in Features          | Extensive core features| Extensive             | Extensive             | Minimal               |
| Learning Curve             | Very Low               | Moderate              | High                  | Low                   |
| Performance                | Very High              | Moderate              | High                  | High                  |
| Community Support          | Growing                | Large                 | Large                 | Moderate              |
| Ideal for Startups         | Yes                    | Yes                   | No                    | Yes                   |
| Installation Requirements  | None                   | Composer              | Composer              | Composer              |
| Source Code Size           | Kilobytes              | Megabytes             | Megabytes             | Kilobytes             |
| View Layer                 | RESTful API and FE     | Blade                 | Twig                  | None                  |

## Contributing

We welcome contributions from the community to improve and enhance LeanPHP. Whether you're a developer, designer, or documentation enthusiast, there are many ways to get involved:

- Report bugs and issues
- Suggest new features and enhancements
- Submit pull requests with code improvements
- Help improve documentation and tutorials

For more information on how to contribute, see the [Contribution Guidelines](contribution-guidelines.md).

## Resources

- [Official Website](https://leanphp.io/)
- [GitHub Repository](https://github.com/leanphp/leanphp)
- [Documentation](https://leanphp.io/docs/)
- [Community Forum](https://forum.leanphp.io/)

Start coding with LeanPHP and save time building your PHP projects!
