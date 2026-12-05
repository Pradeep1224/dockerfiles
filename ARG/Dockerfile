ARG version              #cannot be accessed after from instruction
FROM almalinux:${version:-9}
ARG course="docker" \
    duration="10hrs"
# to get arg values in run time in container 
ENV course=${course} \
    duration=${duration}
RUN echo "${course},${duration},version is ${version}"
CMD ["sleep","200"]