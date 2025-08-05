FROM jenkins/inbound-agent:latest-jdk21

WORKDIR /home/jenkins/agent

USER root

COPY requirements.txt /opt/requirements.txt

# Installer Python 3, pip, venv
RUN apt-get update && \
    apt-get install -y python3 python3-pip python3-venv && \
    python3 -m venv /opt/taurus-venv && \
    /opt/taurus-venv/bin/pip install --upgrade pip && \
    /opt/taurus-venv/bin/pip install -r /opt/requirements.txt

# Installer JMeter 5.6.3
RUN curl -L -o apache-jmeter-5.6.3.tgz https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-5.6.3.tgz && \
    tar -xzf apache-jmeter-5.6.3.tgz -C /opt/ && \
    rm apache-jmeter-5.6.3.tgz && \
    ln -s /opt/apache-jmeter-5.6.3 /opt/jmeter

# Copier la configuration BZT
COPY configs/bzt-config.yml /home/jenkins/.bzt-rc

COPY scripts/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENV PATH="/opt/taurus-venv/bin:/opt/jmeter/bin:$PATH"

USER jenkins
ENTRYPOINT ["/entrypoint.sh"]