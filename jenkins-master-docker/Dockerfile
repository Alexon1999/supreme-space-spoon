FROM jenkins/jenkins:2.521-jdk21

# Workspace directory
WORKDIR /var/jenkins_home

# Expose the Jenkins port
EXPOSE 8080
# JNLP port : connect agents through an inbound TCP connection
EXPOSE 50000

COPY scripts/init.groovy /usr/share/jenkins/ref/init.groovy.d/

# Set the Jenkins home directory
ENV JENKINS_HOME=/var/jenkins_home
ENV JENKINS_SLAVE_AGENT_PORT=50000

RUN mkdir -p /usr/share/jenkins/ref/plugins

COPY --chown=jenkins:jenkins plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli -f /usr/share/jenkins/ref/plugins.txt

# Copy the plugins
COPY plugins/*.hpi /usr/share/jenkins/ref/plugins/