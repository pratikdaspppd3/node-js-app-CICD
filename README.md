# 🚀 Node.js Application Deployment via Jenkins CI/CD

## 📖 Introduction
This project demonstrates the **Continuous Integration and Continuous Deployment (CI/CD)** pipeline setup for a **Node.js application** using **Jenkins**.  
The pipeline automates the process of fetching the latest code from GitHub, installing dependencies, building, testing, and deploying the application to the target server.  

This setup ensures:  
- Faster and more reliable releases 🚀  
- Reduced manual effort ⚡  
- Minimal deployment errors ✅  
- Improved delivery speed for development teams 👨‍💻  

---

## 🛠️ Prerequisites
Before getting started, make sure you have:  
- **Node.js & npm** installed on your local and target server  
- **GitHub repository** containing your Node.js application  
- **Jenkins** installed and running on the CI server  
- **PM2** process manager installed on the target server  
- **SSH key-based authentication** between Jenkins and target server  
- Basic knowledge of **shell scripting** and **Jenkins Pipelines**  

👉 Jenkins setup guide: [Jenkins Set-Up](https://github.com/pratikdaspppd3/node-js-app-CICD.git)  

---

## ⚙️ Step 1: Create Node.js App Server
- Launch an **AWS EC2 Instance** (Ubuntu, t2.micro).  
- Name it: `Node-App-Server`.  
- Open security group ports:  
  - `3000` → for Node.js application  
  - `8080` → for Jenkins server  

![1](screenshots/node-app.png)

![2](screenshots/SG.png)
---

## ⚙️ Step 2: Set Up Node.js on App Server
```bash
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
sudo apt install -y nodejs
sudo apt install npm -y

# Install PM2 for process management
sudo npm install -g pm2
```

---

## ⚙️ Step 3: Copy `.pem` File to Jenkins Server
From your local machine, copy the `.pem` key to Jenkins server using SCP:  
```bash
scp -i <key-file.pem> <key-file.pem> ubuntu@<jenkins-public-ip>:/home/ubuntu
```

Example:  
```bash
scp -i jenkins-file.pem jenkins-file.pem ubuntu@54.81.24.101:/home/ubuntu
```

---

## ⚙️ Step 4: Install Required Jenkins Plugins
On Jenkins UI:  
1. Go to **Manage Jenkins → Plugins → Available Plugins**  
2. Install the following:  
   - `SSH Agent`  
   - `Pipeline`  
   - `SSH Build Agents`  
   - `GitHub`  
3. Restart Jenkins  

---

## ⚙️ Step 5: Create Jenkins Job for Node.js Deployment
1. Click **New Item → Pipeline**  
2. Name it: `NodeJs-Deployment`  
3. Use the Node.js application repo:  
   👉 Example Repo: [NodeJs-JenkinFile-CICD](https://github.com/pratikdaspppd3/node-js-app-CICD.git)  
4. Clone the repo, push to your own GitHub, and link it in Jenkins.  

![3](screenshots/job.png)
---

## ⚙️ Step 6: Create Jenkins Credentials
1. Go to **Manage Jenkins → Credentials → Global**  
2. Add Credential:  
   - Kind: `SSH Username with private key`  
   - ID: `ssh-key-credential`  
   - Username: `ubuntu`  
   - Private Key: paste private key content  

![3](screenshots/credential.png)

---

## ⚙️ Step 7: Configure Pipeline Job
1. In **Pipeline → Definition**, choose: *Pipeline script from SCM*  
2. SCM: **Git**  
3. Repository: your GitHub repo (where Jenkinsfile is stored)  
4. Branch: `main` (or `master` depending on repo)  
5. Script Path: `jenkinfile`  
6. Save → **Build Now**  

✅ Your pipeline will fetch code, install dependencies, and deploy app.  

![vpc](screenshots/output.png)


---

## ⚙️ Step 8: Enable GitHub Webhook
1. In your GitHub repo → **Settings → Webhooks → Add webhook**  
2. Payload URL:  
   ```
   http://<jenkins-public-ip>:8080/github-webhook/
   ```  
   Example:  
   ```
   http://54.81.24.101:8080/github-webhook/
   ```  
3. Select: `application/json` → Add Webhook  

Now, any push to GitHub will trigger Jenkins automatically 🚀  

![vpc](screenshots/webhook.png)

After Making Changes
![vpc](screenshots/final-output.png)
---

## ✅ Summary
This project implements a **Node.js deployment pipeline** using Jenkins CI/CD.  
It covers:  
- Automated build & deployment from GitHub → EC2  
- Secure deployment using **SSH & Jenkins credentials**  
- Zero downtime with **PM2 process manager**  
- GitHub Webhooks for auto-triggered builds  

This ensures **fast, reliable, and repeatable deployments** with minimal manual effort 🎯  

---

## 🤝 Connect With Me

📬 [LinkedIn](www.linkedin.com/in/pratik-das-a47493231)  
💬 Open to discussions on AWS, Linux, Web App Hosting, and DevOps!!
