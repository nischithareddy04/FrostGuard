# FrostGuard ❄️
**AI-Powered Family Winter Safety Companion** — One Platform. Every Family. Safer Winters.

A responsive React + TypeScript demo app with animated winter UI, family safety circle, risk/preparedness indicator, check-ins, planner, Frosty chat UI, weather dashboard, and emergency contact guidance.

## Run locally
1. Install Node.js 20+.
2. Open a terminal in this folder.
3. Run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL Vite prints (usually http://localhost:5173).

Build check: `npm run build`

## Demo vs real integrations
This starter intentionally labels sample weather, risk insights, and local interactions as **DEMO**. It does not claim Cognito, DynamoDB, Bedrock, SNS, or live weather are connected. State changes are browser-session demo interactions; a refresh resets sample data.

## Suggested AWS architecture
React/Vite → Amplify Hosting → Cognito → API Gateway → Lambda (Node.js/TypeScript) → DynamoDB.
Frosty AI: authenticated Lambda → Bedrock. Scheduled reminders: EventBridge Scheduler → Lambda → SNS. Monitoring: CloudWatch.

## AWS implementation roadmap
- Configure Cognito User Pool and frontend client; wire sign-in and protected routes.
- Deploy API Gateway + Lambda handlers with Cognito authorizer.
- Create DynamoDB tables with family/user partition keys and authorization checks.
- Add a weather provider behind Lambda; store provider keys only in backend environment.
- Implement an explainable preparedness scoring engine; persist score snapshots.
- Connect Bedrock in Lambda with safety instructions and actual weather/profile context.
- Configure EventBridge/SNS for scheduled reminders and optional caregiver escalation.
- Deploy frontend to Amplify and backend using AWS SAM or CDK.

## Safety and privacy
- The demo uses placeholder family data. Do not enter real sensitive information.
- No medical diagnosis or medically validated risk score is provided.
- Missing check-ins do not automatically mean a person is in danger.
- SOS is not dispatched automatically. Use local emergency services when there is a genuine emergency.
- Never place AWS secrets in frontend `.env` variables or source code.

## Project structure
`src/App.tsx` — screens and demo interactions
`src/styles.css` — responsive winter theme and motion
`src/main.tsx` — app entry
`docs/aws-architecture.md` — cloud plan
