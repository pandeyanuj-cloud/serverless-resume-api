
# Serverless Resume API

A serverless REST API built with Python, AWS Lambda, API Gateway, DynamoDB, and CloudFormation.

## Project Overview

This project provides a REST API to retrieve structured resume information through individual endpoints or as a complete resume.

The project is developed and tested locally using Flask and LocalEmu, with AWS infrastructure defined using CloudFormation.

## Architecture

- **API Gateway:** REST API entry point
- **AWS Lambda:** Serverless request processing
- **Amazon DynamoDB:** Resume data storage
- **AWS IAM:** Access management
- **AWS CloudFormation:** Infrastructure as Code
- **Python and Boto3:** Backend development
- **Pytest:** Automated testing

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/resume` | Complete resume |
| GET | `/resume/personal` | Personal information |
| GET | `/resume/experience` | Work experience |
| GET | `/resume/education` | Education |
| GET | `/resume/skills` | Technical skills |

## Local Setup

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Configure LocalEmu credentials:

```powershell
$env:AWS_ACCESS_KEY_ID="test"
$env:AWS_SECRET_ACCESS_KEY="test"
$env:AWS_DEFAULT_REGION="ap-south-1"
$env:AWS_ENDPOINT_URL="http://localhost:4566"
```

Start the API:

```powershell
python local_server.py
```

Open:

`http://127.0.0.1:5000`

## Run Tests

```powershell
python -m pytest tests/ -v
```

## Project Structure

```text
serverless-resume-api/
├── lambdas/
├── data/
├── cloudformation/
├── config/
├── tests/
├── docs/
├── scripts/
├── local_server.py
├── requirements.txt
└── README.md
```

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment Guide](docs/deployment-guide.md)

## Project Status

- [x] Local DynamoDB setup
- [x] Resume data seeding
- [x] Lambda handler development
- [x] Flask local API
- [x] Automated tests
- [x] Initial CloudFormation template
- [ ] Complete AWS deployment configuration
- [ ] API authentication and throttling
- [ ] AWS deployment

## Disclaimer

This project has been tested locally. It has not yet been deployed to a live AWS environment.

## License

MIT License
```

Save using `Ctrl + S`.

**Tell me when it's saved.**