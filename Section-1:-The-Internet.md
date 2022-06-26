# How does the internet work?
## What is the Internet?

The internet is not an imaginary cloud floating above us that is invincible.
At it’s simplest form, the internet is a long wire which connects multiple computers to one another.
Certain computers need to be connected 24 hours a day, these devices are called servers. The devices 
that you and I use to connect to these so called servers are known as clients.

To make things easier, you can imagine a servers as a massive library containing all the information that
you’ll need or want.

Just thinking about the vast scale of all the information contained in our library, the one issue that comes to mind is speed.
Surely it has to be super slow if you search for something and the librarian has to go through tons of information to get you 
what you want.

What actually happens behind the scenes. When you search for something, your bowser will send a message to your Internet
Service Provider (ISP) and your ISP will then relay that to a DNS, or Domain Name Server.

Now a DNS is essential a very efficient phonebook. The DNS will lookup in it’s database what the IP address is to the computer 
that you are searching for, i.e. www.google.com (216.58.210.46). Every computer that is connect to the internet has an IP address, which is unique to 
every computer. The IP address is essentially like the address of your mailbox. Once the DNS finds that IP address it sends it back to your
computer to tell it where to go. 

After that you will send a direct request to that IP address through your ISP and it will be delivered through what we call the Internet Backbone.
The internet Backbone, is literally the infrastructure that the internet is built on. It is tons of wires laid out under the ocean all over the world.

![Screenshot 2022-06-22 210741](https://user-images.githubusercontent.com/67701001/175117114-54e7cc0a-8013-4d2c-8098-fe06e2e2b809.png)

You can head over to [Submarine Cablemap](https://www.submarinecablemap.com/) to explore some more.

After all of this your computer now knows where the server is located of the information you are trying to request. The server send back all the relevant files
that you need to view the Google home page on your computer.

You can go to your browser and type in the IP address for Google, 216.58.210.46, and it’ll bring up the google home page. Pretty neat isn’t it?

## How do Websites Work?

What does HTML, CSS and JavaScript do?

To access a website the first step is to get a browser, i.e. Chrome, Firefox, Edge etc.

Each website mainly consists of these three files, HTML, CSS and JavaScript. There are tons of other types of files, but for know we
will focus on these ones.

![Screenshot 2022-06-22 211312](https://user-images.githubusercontent.com/67701001/175118079-b429b052-a8a2-4ee7-b25c-9d209a227fb5.png)

Each file serves a specific purpose.

HTML:
* Responsible for the structure of the website.
* The frame of your “house”.  

CSS:
* This file contains the style of the website.
* What your house looks like in terms of paint color, decorations etc.

JavaScript:
* This is where the websites get’s told what to do and how to do it.
* For example, how to flush a toilet or turn on the lights in your house.