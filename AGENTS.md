# AGENTS.md

This file serves as a guide for development and agent-assisted tasks, capturing the project's technical stack and critical architectural requirements for IzPack.

### Technical Stack
- **Java Version**: The project requires Java 17 as the baseline, as configured in the root `pom.xml`.
- **Testing Framework**: The project uses JUnit 5 (`junit-jupiter`).
- **Assertion Framework**: The project uses AssertJ (`assertj-core`).

### Architectural Note
IzPack is a platform-independent installer. A key requirement is its ability to perform operations outside the installation directory, such as writing configuration files to absolute paths on the target system, which is essential for platform-specific setup completion.

### Key Documentation Areas
Developers and agents should refer to these areas when extending or modifying IzPack:
- **Installation Creation**: Defining the structure and contents of the installer.
- **Launching**: Mechanisms for executing the installer.
- **Logging**: Troubleshooting and monitoring the installation process.
- **Extending IzPack**: Creating custom panels, listeners, and actions.
