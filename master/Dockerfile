FROM ubuntu:22.04

RUN apt-get update && apt-get install -y openssh-server sudo
RUN useradd -m -s /bin/bash mpiuser && echo "mpiuser:mpiuser" | chpasswd
RUN mkdir /var/run/sshd

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]