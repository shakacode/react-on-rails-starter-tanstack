FROM public.ecr.aws/docker/library/busybox:1.37
ARG GIT_COMMIT=none
RUN mkdir -p /www && echo "cpflow test fixture ${GIT_COMMIT}" > /www/index.html
CMD ["sh", "-c", "trap \"exit 0\" TERM; httpd -f -p 3000 -h /www & wait"]
