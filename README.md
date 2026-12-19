# Cloud Computing Lab 13 - CI/CD React App

React app (Vite, React 18) deployed with AWS CI/CD: CodePipeline, CodeBuild and CodeDeploy.

- **Student:** Amin Khan (23MDBCS495), BS CS (AI), 7th Semester, UET Mardan
- **Course:** Cloud Computing Lab, Sir Muhammad Yousaf
- **App:** the Lab-11 React app (`y-react-app`), Vite build outputs to `build/`

## CI/CD files

- `buildspec.yaml` - CodeBuild: Node.js 20, `npm install`, `npm run build`, artifacts from `build/`
- `appspec.yaml` - CodeDeploy: copies the build output to `/home/ec2-user/app` and runs `scripts/restart_nginx.sh` after install
- `scripts/restart_nginx.sh` - restarts Nginx on the EC2 instance

## Run locally

```bash
npm install
npm run build
```
