# pull
sudo docker pull jenkins/jenkins:lts

# run
sudo docker run -d \
  --name jenkins-container \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts

# get pass
docker exec -it jenkins-container cat /var/jenkins_home/secrets/initialAdminPassword - e557b6199b4a4a5b8ac412d155c71a87

# next steps
 - goto http://localhost:8080 
 - paste pass 
 - Install Suggested Plugins 
 - Admin user 
 - install git, git integration plugin
 - create git repo
 - In Jenkins:
    - Click New Item → Freestyle project
    - Name it: GitHub-Build-Test
    - Under Source Code Management, select Git
    - Paste your GitHub repo URL
    - If private, add credentials (GitHub username + PAT)
    - Scroll to Build Triggers
    - Enable: GitHub hook trigger for GITScm polling
 - Then in Github
    - repositories -> settings -> webhook
        - Add new webhook:
            - Payload URL: http://<your-system-ip>:8080/github-webhook/
            - Content type: application/json
            - Select: “Just the push event”
            - Save webhook
 - Go to Build → Add build step → Execute shell
    - echo "Building Project..."
      ls -l
      echo "Build completed successfully."
      