# What is WebP?
WebP is an image file format developed by Google intended as a replacement for JPEG, PNG, and GIF file formats. It supports both lossy and lossless compression, as well as animation and alpha transparency.

![WebP_IMAGE](https://developers.google.com/static/speed/webp/images/webplogo.png)

__Reference: https://developers.google.com/speed/webp__

# How to Try to Execute
## Simple Method: 
__python convert_img_fmt_to_webp(CUI).py__

## GUI version[recommended for Beginners]: [☞GUI version](https://github.com/myon-bioinformatics/convert_img_fmt_to_webp-GUI-)
<img src="https://github.com/myon-bioinformatics/scapy_GUI_for_Beginners/blob/main/GUI_IMAGE.webp" width="300">

## Use Docker 
<img src="https://www.docker.com/wp-content/uploads/2022/03/horizontal-logo-monochromatic-white.png.webp" width="100">

### How to Try to Use Docker Commands(Basic)
1. docker build ./ -t convert_img_fmt_to_webp_cui

1. docker images

1. docker run --name convert_img_fmt_to_webp_docker -it convert_img_fmt_to_webp_cui:latest

    >__Info__(Successed: Convert image files to webp files in img_folder AND print(All Completed!)

1. docker ps -a

1. docker inspect convert_img_fmt_to_webp_docker

    >__Info__ Please Notes yourself "Mounts"["Source"]. For example, "/var/lib/docker/volumes/~#abcd/_data

1. docker container prune

    >__Option__: sudo sh -c "cd /var/lib/docker/volumes/~#abcd_data; ls -lsa"
