# Ansible Automation Lab

## Overview
This repository contains a modular and portable Ansible project designed to demonstrate best practices in infrastructure as code, configuration management, and automation workflows. The project structure is optimized for maintainability, portability, and compatibility with standard linting tools.

## Project Structure
The project follows a strict directory structure to ensure separation of concerns:

- `data/`: Input data files (CSV, temporary generated configs).
- `playbooks/`: Executable Ansible playbooks.
- `templates/`: Jinja2 templates for configuration generation.
- `vars/`: Variable definitions and external configuration files (JSON).

## Key Features
- **Portable Paths**: Utilization of `{{ playbook_dir }}` to avoid relative path issues and ensure execution independence.
- **Defensive Programming**: Implementation of `block/rescue` logic for robust service management.
- **Dynamic Configuration**: Parsing of JSON/CSV data files into Ansible structures for template rendering.
- **Conditional Logic**: Usage of Ansible Facts to handle multi-OS environments.
- **Linting Compliant**: Structure and coding style verified against `ansible-lint` standards.

## Usage
### Prerequisites
- Ansible core 2.15+
- ansible-lint

### Running Playbooks
To execute a playbook, navigate to the `playbooks/` directory:
```bash
ansible-playbook playbooks/generate_config.yml

## Dynamic Variables
Some playbooks support dynamic overrides via extra vars. Example:
```bash
ansible-playbook playbooks/config_priority.yml -e "app_environment=production" -e "max_retries=10"
