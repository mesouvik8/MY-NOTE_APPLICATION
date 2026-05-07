## How to Access Ansible and Jenkins

### 1. **Access Jenkins** (Web UI)

**URL:** `http://localhost:8080`

**First Time Setup:**
1. Open http://localhost:8080 in browser
2. Get initial admin password:
   ```bash
   docker logs jenkins-server | grep -i "Please use the following password"
   ```
3. Paste password and unlock Jenkins
4. Install suggested plugins
5. Create first admin user

**Create a Pipeline Job:**
1. Click "New Item"
2. Enter job name: "Deploy-Note-App"
3. Select "Pipeline"
4. Under "Pipeline" section, paste your Jenkinsfile content
5. Click Save and "Build Now"

---

### 2. **Access Ansible**

**Run Ansible Playbook:**
```bash
docker exec ansible-server ansible-playbook -i inventory.ini deploy.yml
```

**Check Ansible version:**
```bash
docker exec ansible-server ansible --version
```

**Run ad-hoc command:**
```bash
docker exec ansible-server ansible localhost -m ping
```

---

### 3. **Verify Containers are Running:**
```bash
docker ps | grep -E "jenkins|ansible"
```

---

### 4. **Ansible Playbook Command:**
From your project directory:
```bash
cd C:\notes-app
docker exec -w /workspace ansible-server ansible-playbook -i inventory.ini deploy.yml
```

This will deploy your app using the Ansible playbook.

---

### 5. **Jenkins Pipeline File (Jenkinsfile):**
Your Jenkinsfile is already created at `C:\notes-app\Jenkinsfile`

---

### 6. **Quick Start:**
```bash
# Start Jenkins and Ansible
docker compose -f devops-stack.yml up -d

# Wait 30 seconds for Jenkins to start
sleep 30

# View Jenkins initial password
docker logs jenkins-server

# Run Ansible deployment
docker exec -w /workspace ansible-server ansible-playbook -i inventory.ini deploy.yml
```

---

### Endpoints:
- **Jenkins:** http://localhost:8080
- **Note App:** http://localhost
- **Timestamp API:** http://localhost/api/timestamp (updates every second)
- **Health Check:** http://localhost/api/health

