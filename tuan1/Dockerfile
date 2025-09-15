FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    sudo \
    wget \
    curl \
    vim \
    xfce4 \
    xfce4-goodies \
    tightvncserver \
    openssh-server \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash docker && \
    echo "docker:docker" | chpasswd && \
    adduser docker sudo

RUN mkdir /var/run/sshd

USER docker
RUN mkdir -p /home/docker/.vnc && \
    echo "123456" | vncpasswd -f > /home/docker/.vnc/passwd && \
    chmod 600 /home/docker/.vnc/passwd

RUN echo "#!/bin/bash\nxrdb $HOME/.Xresources\nstartxfce4 &" > /home/docker/.vnc/xstartup && \
    chmod +x /home/docker/.vnc/xstartup

USER root

EXPOSE 22 5901

CMD /usr/sbin/sshd && \
    su - docker -c "vncserver :1 -geometry 1280x800 -depth 24" && \
    tail -f /dev/null
