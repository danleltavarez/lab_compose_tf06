FROM nginx:alpine
 
LABEL maintainer="lab-tf06"
 
RUN apk add --no-cache iputils
 
COPY index.html /usr/share/nginx/html/index.html
 
EXPOSE 80