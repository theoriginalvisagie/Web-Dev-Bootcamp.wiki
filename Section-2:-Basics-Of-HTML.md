# Intro To HTML:

Your browsers main purpose is to translate your HTML files into viewable assets you can see on your screen. For example if we take the following snippets of code:

```
<head>
  <title>Hello</title>
</head>
```
```
<body>
  <h1>Hello World!</h1>
</body>
```
The following will be generated in your browser:
![Screenshot 2022-06-26 184549](https://user-images.githubusercontent.com/67701001/175824922-b8a3b099-e033-4907-be2f-58da3b0c5070.png)

HTML stands for HyperText Markup Language. You can use HTML to specify what needs to be your website. A great place to play around is [CodePen](https://codepen.io/pen/). This is what we call an online editor. You can try a whole bunch of different things here without having to signup or use valuable hard drive space on your computer.

Here is something to try, head over to your favorite Wikipedia page, I am goin to use [Boeing's](https://en.wikipedia.org/wiki/Boeing) page. We are going to try and replicate the following:
![Screenshot 2022-06-27 192521](https://user-images.githubusercontent.com/67701001/175999722-9db62b0b-cbf4-412e-801d-7528027ff5a5.png)

As you can see we have a heading, a horizontal line, a sub heading and a sentance.
We will need a heading tags, a horizontal rule and a paragraph tag. In [CodePen](https://codepen.io/pen/) you can type the following:

```
<h1>Boeing</h1>
<hr>
<h2>From Wikipedia, the free encyclopedia</h2>
<p>The Boeing Company is an American multinational corporation that designs, manufactures, and sells airplanes, rotorcraft, rockets, satellites, telecommunications equipment, and missiles worldwide.</p>
```

This is what should pop up:
![Screenshot 2022-06-27 193129](https://user-images.githubusercontent.com/67701001/176000792-f9defafc-1c5c-419b-9d48-206c935e68d7.png)

Pretty neat hey!?

You will notice that each HTML element, as we call them, start with a "<" and end with a ">". Some elements need to be open and closed, while others don't have to, i.e. a heading needs to be told where to start and where to stop, that is why we have the opening tag: ```<h1>``` and then the text, and after the closing tag ```</h1>```. We'll jump into this in more detail a bit later. For now play around with the HTML tags and see what happens.

