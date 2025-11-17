"# DevOps Git Practice" 
"This is a new line" 

create index.html:
style.css:

intialize git:
git init
git add .
git commit -m "Initial commit: two-page travel site"
git remote add origin https://github.com/<your-username>/travel-agency-site.git
git branch -M main
git push -u origin main

Dockerfile:
# Use official nginx image to serve static files
FROM nginx:stable-alpine

# Remove default nginx content
RUN rm -rf /usr/share/nginx/html/*

# Copy site content into nginx's serving directory
COPY . /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start nginx in foreground (default command)
CMD ["nginx", "-g", "daemon off;"]


.dockerignore:
.git
node_modules
*.log


run:
docker build -t travel-agency:1.0 .
docker run -d --name travel-site -p 8080:80 travel-agency:1.0
