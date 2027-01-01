Video link: https://youtu.be/5WHDgkk3X40?is=17DPmDzCiBmxhVey

Project Summary
I made an interactive website about the hidden costs of an electric toothbrush. I drew seven pictures and used CSS to show teeth getting cleaner as we brush. Visitors can then take the toothbrush apart and click on each part to learn about it. For example, clicking on the battery shows some of the health risks workers face when making it. I used HTML, CSS and JavaScript to build the website. Next, I want to load the toothbrush facts from a JSON file and get the Ask AI button to show an answer from Claude.

What I Did

I made an interactive website about electric toothbrushes. I drew seven pictures and used CSS to turn them into a short animation that shows teeth getting cleaner as we brush. Visitors can play the animation at different speeds, then take the toothbrush apart with a few clicks. I used JavaScript to make the parts move and show a short fact when someone clicks on them.
I hope that as visitors explore each part, they also discover some of the hidden costs of using an electric toothbrush, from the plastic waste it leaves behind to the health risks some workers face when making its battery.

How I Used AI

I didn’t know how to connect my website to Claude, so I asked AI to help me write the code. When visitors click “Ask AI”, the website sends a question to Claude and shows the answer on the page.

How to Open the Website

1.Install the Live Server extension in VS Code.
2.Open the yuhan project0 folder in VS Code.
3.Right-click index.html and select Open with Live Server.
Tools and Dependencies
1.VS Code and Live Server – To open and preview the website.
2.HTML, CSS and JavaScript – To build the pages, animate the toothbrush and make its parts clickable.
3.Anthropic API key – To get an answer from Claude when visitors click Ask AI.

Tools and Dependencies

VS Code
HTML, CSS and JavaScript
Node.js 18
API key

File Index

Project0 .pptx: My project slides.
yuhan project0/: The folder with all the website files below.
index.html: The first page with the bathroom and toothbrush.
style.css: The colours and layout of the first page.
inside.html: Facts about each toothbrush part and links to my sources.
inside.css: The colours and layout of the parts page.
inside.js: Moves the parts, shows facts and controls the Ask AI button.
server.js: Runs the local server and sends questions to Claude.
assets/: Pictures of the bathroom, toothbrush, parts and teeth.
ct1-week3-sprite-animation-web/: The animation page, pictures and code for the play, stop and speed controls.
data/facts.json: Sample facts about smart glasses from class.
tutorial.html: A class guide on how to bring a 3D model from Blender into a web page.
README.md: Instructions for the original class project.
RESOURCES.md: Links to tools and examples from class.
