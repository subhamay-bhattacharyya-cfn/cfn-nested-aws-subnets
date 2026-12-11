## [unreleased]

### 🚀 Features

- Refactor repository structure and update CloudFormation templates
- Update parameters.json with initial VPC configuration
- Enhance CloudFormation template with NAT gateway support and improved subnet routing
- Update CI workflow description and enhance README for nested stack template clarity
- Add MapPublicIpOnLaunch property to subnets based on IsPublic condition
- Add 'private' option to SubnetQualifier parameter and update constraint description
- Add ARN outputs for subnets in CloudFormation template
- Simplify subnet naming by removing '-pvt' suffix from tags in CloudFormation template

### 🐛 Bug Fixes

- Restore push and pull_request triggers in CI workflow

### 📚 Documentation

- Document Name tag format in CloudFormation template

### ⚙️ Miscellaneous Tasks

- Remove unused parameters from CloudFormation template
- Remove semantic release configuration and related scripts
