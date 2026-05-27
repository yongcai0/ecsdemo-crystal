![Build Status](https://codebuild.us-east-2.amazonaws.com/badges?uuid=eyJlbmNyeXB0ZWREYXRhIjoiS3laajZnV2dKQkdqUjNaNXB0Y0p2ZS8wcjVKMnltbFVPMmhQcVFaLzR3eEhlZk5pOEtaVkYrV05VM1BTUzFjb05ORjJzMEtmdHBjZ2RVWGpGN2RIdEVFPSIsIml2UGFyYW1ldGVyU3BlYyI6Ink2azhiRTNtUGFnTXN1N2UiLCJtYXRlcmlhbFNldFNlcmlhbCI6MX0%3D&branch=master)

# Amazon ECS Workshop

This is part of an Amazon ECS workshop at https://ecsworkshop.com

## Environment Setup

The `docker-compose.yml` uses the `AWS_REGION` environment variable to configure the CloudWatch Logs (`awslogs`) driver.

### Setting `AWS_REGION`

1. **Copy the example env file** and fill in your region:
   ```bash
   cp .env.example .env
   # Edit .env and set AWS_REGION to your target region (e.g. us-west-2)
   ```

2. **Or export it directly** in your shell before running `docker-compose`:
   ```bash
   export AWS_REGION=us-east-1
   docker-compose up
   ```

3. **AWS CodeBuild**: `AWS_REGION` is provided automatically as a built-in environment variable, so no extra configuration is needed in CI.
