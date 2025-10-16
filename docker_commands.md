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