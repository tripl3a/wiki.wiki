# Continuous Training

In detail, a CT job:

1. Builds the training environment and provisions it
2. Submits a training job
3. Publishes any training reports
4. Registers the trained model in the registry
   - needs review & approval

Two events can trigger CT:

1. When the source code changes
2. When the source data changes (and business conditions are met to train a new version of the model)

Usually in ML projects, a CI job:

- Builds the training and inference environment
- Enforces data expectations
- Enforces code quality
- Runs tests
- Publishes test and code quality results
- Runs smoke training

Continuous Deployment (CD)

- Stage 1: Model evaluation
  - if criteria are met continue to next stage 
- Stage 2: Model Deployment
  - Create a release
  - Create a deployment
  - Smoke tests

Source: https://santiagof.medium.com/mlops-say-hello-to-continuous-training-ct-69afa83014f1