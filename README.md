# Zondus Tech Portfolio

My personal portfolio website, showing my automation work.

**Live site:** https://uzowilliams.github.io/Williams-Portfolio/

## Built with
- HTML, hosted on GitHub Pages
- Contact and call-request forms connected to n8n

## Docker
I also packaged this site with Nginx and ran it on an AWS EC2 server:

    docker build -t my-portfolio .
    docker run -d -p 80:80 my-portfolio
