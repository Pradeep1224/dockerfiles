# FROM almalinux:9
# RUN cd /tmp
# RUN mkdir docker
# RUN echo "${PWD}"
# CMD ["sleep","300"]

#above will not create directory docker in /tmp it creates in /

FROM almalinux:9
WORKDIR /tmp
RUN mkdir docker
RUN echo "${PWD}"
CMD ["sleep","300"]