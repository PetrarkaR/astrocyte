# NAAEV presentation
Outline of the presentation:
- Problem
- Goal
- Solution
- Timeline
- Marketing and sustainability
- Budget
- Who we are

## Problem
Disabled people do not have a way of traversing the city without the help of an outside factor when planning where to go. It creates uncertainty and makes travelling uneasy. 

## Goal
Make an app that has all the data disabled people need to go around the city just like normal people do with google maps. The thing is that disabled people don't really have a way of knowing where they can go.

## Solution
Solution splits itself into incorporating a few different components into the final product:
- The main problem to solve is how to analyze GSV pictures to conclude how wide is the sidewalk
- Secondary problem is to solve how to define what terrain we are traversing in the sense of - dirt gravel blah blah @REVISION,  potholes and such different obstacles.
- Tertiary problem - webscrape info off of available web platforms to make adapting easier






# Execution 
[First picture](https://www.google.com/maps/place/Pantelejska,+Ni%C5%A1/@43.3282659,21.9087824,3a,75y,11.35h,85.13t/data=!3m7!1e1!3m5!1sX4Siz_VuNrS38NDQ_W4xUw!2e0!6shttps:%2F%2Fstreetviewpixels-pa.googleapis.com%2Fv1%2Fthumbnail%3Fcb_client%3Dmaps_sv.tactile%26w%3D900%26h%3D600%26pitch%3D4.87273795642524%26panoid%3DX4Siz_VuNrS38NDQ_W4xUw%26yaw%3D11.353883583390864!7i13312!8i6656!4m6!3m5!1s0x4755b0c4f7f69c4d:0x1b74c7380d780b06!8m2!3d43.3282401!4d21.9066256!16s%2Fg%2F1tltl4l2?entry=ttu&g_ep=EgoyMDI1MTExNy4wIKXMDSoASAFQAw%3D%3D)


- Need to extract screenshots from GSV and do image processing to distinguish between directions a disabled person can go
- Do hole recognition to map hole density from GSV using Yolo
- Scrape some data



#projects