# Private 3-Tier App (Sandhya)

## Architecture
Bastion → Private ALB → Private App → Private RDS

## Steps
1. Replace YOUR_RDS_ENDPOINT in backend/server.js
2. Build Docker image:
   docker build -t private-app .
3. Run container:
   docker run -d -p 3000:3000 private-app

## Notes
- App runs on port 3000
- ALB should forward traffic to port 3000
- Ensure security groups are properly configured
