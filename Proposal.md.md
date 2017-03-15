## Name
Andrew Nelson, Michael GRiffith

## Email
andrew2nelson@gmail.com  mgriff09@calpoly.edu

## Synopsis
We will make a rendering engine in WebGL that runs in browser and renders static scenes that are described in JSON document format.  The format of this JSON document will be specified with human writability in mind so that users can write documents and open them with the tool to see their scene rendered in 3D.

## Benefit
This project makes scenes very easy to distribute because they can be rendered in browser.  Because the documents are described in JSON format, they are very easy to inspect by hand and can be diff'ed easily using text-based version control software.  

In other words, because JSON documents are human-readable text documents, software like github has an easier time finding and reporting the difference between different versions of the same file.

## Deliverables
 1. The program that renders a given JSON document
 2. Some demo JSON documents

## Project Details
The goal of this project is to create a diff-friendly file format for describing 3D scenes and to write a browser-based program that can render these documents.  The browser program will be written in Javascript and use WebGL.  A JSON schema will be created to define the format of the scene-description file format.

## Project Schedule
### By Fri. 3. March
Have some simple shapes represented in our JSON file format.
Be able to render single shapes int he browser using WebGL
Have a reasonable default configuration for lighting and colors
Write python script to convert some simple .obj files into our JSON file format

### By Fri. 10. March
Be able to represent a scene as a combination of multiple shapes, each shape having a series of transformations applied to it before finally being rendered.  
Have some simple transformations implemented such as translate, scale, and rotate.

### By Fri. 17. March
Be able to configure some lighting options in our scene description file format.
Be able to apply some basic texturing with our scene description file format
Have 2 example scenes that look kinda cool

### By Wed. 22. March
Have the program report errors gracefully