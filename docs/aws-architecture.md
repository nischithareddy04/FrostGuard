# FrostGuard AWS Architecture (implementation guide)

## Flow
Browser React app → Amplify Hosting → Cognito sign-in → API Gateway (Cognito authorizer) → Lambda handlers → DynamoDB.
Bedrock is invoked only from a secured Lambda. EventBridge Scheduler invokes a reminder Lambda which can send SNS notifications. CloudWatch captures logs and alarms.

## Core services
- Cognito: user identity, email verification, password reset, JWTs.
- API Gateway: HTTPS endpoints, authorization, throttling.
- Lambda: profile, family, risk, check-in, planner, weather, AI, alerts.
- DynamoDB: user/family profiles, check-in history, risk history, alerts.
- Bedrock: grounded conversational winter guidance; no invented weather facts.
- SNS + EventBridge: opt-in reminders and configured escalation.
- CloudWatch: logs, metrics, alarms.
- Amplify Hosting: frontend CI/CD from Git repository.

## Security checklist
- Cognito authorizer on private APIs.
- Check family membership and role in every Lambda; never trust client-supplied owner IDs.
- IAM least privilege per Lambda.
- Secrets in backend environment/Secrets Manager only.
- Validate request bodies and rate-limit chat/SOS.
- Collect only necessary information; consent for contact notifications/location.
- Never treat missed check-in alone as proof of danger.
- Do not claim emergency services were dispatched unless a real, confirmed integration exists.

## Demo truthfulness
The included app is a frontend demo. Weather and family entries are sample data. No AWS services are connected until the team configures and deploys the resources above.
