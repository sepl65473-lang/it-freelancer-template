FROM nginx:alpine
# Copy the built files from dist to the nginx public directory
COPY ./marketing-site/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
