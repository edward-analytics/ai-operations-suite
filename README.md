# AI Operations Suite

A lightweight, responsive landing page linking to two separately hosted applications:
- LeanPilot AI: https://leanpilot-ai.onrender.com
- OpsDecision AI: https://opsdecision-ai.onrender.com

## Deploy on Render as a Static Site

1. Create a GitHub repository named `ai-operations-suite`.
2. Upload the contents of this package (not the ZIP file) to the repository root.
3. In Render, choose **New + → Static Site** and connect the repository.
4. Set:
   - Branch: `main`
   - Root Directory: leave blank
   - Build Command: leave blank
   - Publish Directory: `public`
5. Deploy.

This landing page does not combine the applications' code, accounts, or data. It provides navigation to each independent application. Confirm the OpsDecision AI service is deployed before sharing its link publicly.
