# Introduction to Web Applications
 
## Table of Contents
 
- [1. Introduction](#1-introduction)
  - [1.1 Web Applications vs. Websites](#11-web-applications-vs-websites)
  - [1.2 Web Applications vs. Native OS Applications](#12-web-applications-vs-native-os-applications)
- [2. Web Application Layout](#2-web-application-layout)
  - [2.1 Web Application Infrastructure](#21-web-application-infrastructure)
  - [2.2 Web Application Components](#22-web-application-components)
  - [2.3 Web Application Architecture](#23-web-application-architecture)
  - [2.4 Microservices](#24-microservices)
  - [2.5 Serverless](#25-serverless)
  - [2.6 Architecture Security](#26-architecture-security)
- [3. Front End vs. Back End](#3-front-end-vs-back-end)
  - [3.1 Front End](#31-front-end)
  - [3.2 Back End](#32-back-end)
- [4. HTML](#4-html)
  - [4.1 URL Encoding](#41-url-encoding)
  - [4.2 Document Object Model (DOM)](#42-document-object-model-dom)
- [5. Cascading Style Sheets (CSS)](#5-cascading-style-sheets-css)
- [6. JavaScript](#6-javascript)
- [7. Front End Vulnerabilities](#7-front-end-vulnerabilities)
  - [7.1 Sensitive Data Exposure](#71-sensitive-data-exposure)
  - [7.2 HTML Injection](#72-html-injection)
- [8. Securing Front/Back End](#8-securing-frontback-end)
  - [8.1 Top 20 Developer Mistakes](#81-top-20-developer-mistakes)
  - [8.2 OWASP Top 10](#82-owasp-top-10)
 
---
 
## 1. Introduction
 
Web applications are interactive applications that run on web browsers. They usually adopt a **client-server architecture** to run and handle interactions. They typically have:
 
- **Front end components** — the website interface, or "what the user sees", running on the client-side (browser).
- **Back end components** — the web application source code, running on the server-side (back end server/databases).
 
This allows organizations to host powerful applications with near-complete real-time control over their design and functionality while being accessible worldwide. Typical examples include online email services like Gmail, online retailers like Amazon, and online word processors like Google Docs.
 
Web applications are not exclusive to giant providers like Google or Microsoft — they can be developed by any web developer and hosted on any common hosting service. This is why today there are millions of web applications on the internet, with billions of users interacting with them every day.
 
### 1.1 Web Applications vs. Websites
 
In the past, we interacted with websites that were **static** and could not be changed in real time. Traditional websites were statically created to present specific information, which would not change with user interaction. To change the content, developers had to edit the corresponding page manually. These static pages contain no functions and therefore produce no real-time changes. This type of website is known as **Web 1.0**.
 
![Web 1.0 vs Web 2.0](images/Pasted%20image%2020261127013626.png)
 
Most websites today run web applications, or **Web 2.0**, presenting dynamic content based on user interaction. Web applications are fully functional and can perform various functionalities for the end user, while websites lack this. Other key differences include:
 
- Being modular
- Running on any display size
- Running on any platform without being optimized
 
### 1.2 Web Applications vs. Native OS Applications
 
Unlike native operating system (native OS) applications, web applications are **platform independent** and can run in a browser on any operating system. They do not need to be installed on the user's system, since their functionality is executed remotely on the server, consuming no space on the end user's hard drive.
 
Another advantage is **version unity**: all users access the same version of the application, which can be continuously updated without pushing updates to each user. Updates happen in a single location (the webserver) without developing different builds for each platform, which dramatically reduces maintenance and support costs.
 
---
 
## 2. Web Application Layout
 
No two web applications are identical. Businesses create web applications for a multitude of uses and audiences; they are designed and programmed differently, and back end infrastructure can be set up in many ways. It is important to understand how web applications run behind the scenes, their structure, their components, and how they fit into a company's infrastructure.
 
Web application layouts consist of many layers, summarized in three main categories:
 
| Category | Description |
| :--- | :--- |
| **Web Application Infrastructure** | Describes the structure of required components, such as the database, needed for the web application to function as intended. Since the web application can run on a separate server, it is essential to know which database server it needs to access. |
| **Web Application Components** | All the components that the web application interacts with, divided into three areas: `UI/UX`, `Client`, and `Server` components. |
| **Web Application Architecture** | All the relationships between the various web application components. |
 
### 2.1 Web Application Infrastructure
 
Web applications can use many infrastructure setups, also called **models**. The most common ones are:
 
- `Client-Server`
- `One Server`
- `Many Servers - One Database`
- `Many Servers - Many Databases`
 
#### Client-Server
 
Web applications often adopt the client-server model. A server hosts the web application and distributes it to any clients trying to access it.
 
In this model, there are two types of components:
 
- **Front end** — usually interpreted and executed on the client-side (browser).
- **Back end** — usually compiled, interpreted, and executed by the hosting server.
 
When a client visits the web application's URL (e.g., `https://www.acme.local`), the server serves the main web application interface (`UI`). When the user clicks a button or requests a specific function, the browser sends an **HTTP request** to the server, which interprets it and performs the necessary task(s) (logging the user in, adding an item to the shopping cart, browsing to another page, etc.). Once the server has the required data, it sends the result back to the client's browser, which displays it in a human-readable way.
 
> [!NOTE]
> The Hack The Box Academy itself is a web application, developed and hosted by Hack The Box (webserver), which we access and interact with using our web browser (client).
 
Even though most web applications use a client-server front/back end architecture, there are many design implementations.
 
#### One Server
 
The entire web application — or even several web applications — and all their components, including the database, are hosted on a **single server**. This design is straightforward and easy to implement, but it is also the **riskiest**.
 
![One Server model](images/Pasted%20image%2020261127014919.png)
 
- If any web application hosted on the server is compromised, **all** web applications' data is compromised — an "*all eggs in one basket*" approach.
- If the webserver goes down for any reason, all hosted web applications become inaccessible until the issue is resolved.
 
#### Many Servers - One Database
 
The database is separated onto its own **database server**, and the web applications' hosting servers access it to store and retrieve data. It can be many-servers-to-one-database or one-server-to-one-database, as long as the database is on its own server.
 
![Many Servers - One Database model](images/Pasted%20image%2020261127014954.png)
 
This model allows several web applications to access the same data without syncing it between them. The web applications can be replicas of one main application (primary/backup) or separate applications that share common data.
 
The main security advantage is **segmentation**: each main component is hosted separately.
 
- If one webserver is compromised, the others are not directly affected.
- If the database is compromised (e.g., through SQL injection), the web application itself is not directly affected.
 
> [!IMPORTANT]
> Access control measures are still required after segmentation, such as limiting each web application's access to only the data it needs to function.
 
#### Many Servers - Many Databases
 
Builds on the previous model, but within the database server, **each web application's data is hosted in a separate database**. Each web application can only access its private data and the common data shared across applications. Each database can also be hosted on its own database server.
 
![Many Servers - Many Databases model](images/Pasted%20image%2020261127015051.png)
 
This design is widely used for **redundancy**: if any webserver or database goes offline, a backup takes its place to reduce downtime. Although it is harder to implement and may require tools like [load balancers](https://en.wikipedia.org/wiki/Load_balancing_(computing)), it is one of the best choices for security due to proper access control and asset segmentation.
 
Besides these models, there are others such as [serverless](https://aws.amazon.com/lambda/serverless-architectures-learn-more) web applications and applications built on [microservices](https://aws.amazon.com/microservices).
 
### 2.2 Web Application Components
 
Each web application can have a different number of components. Nevertheless, all components of the models above can be broken down into:
 
1. **Client**
2. **Server**
   - Webserver
   - Web Application Logic
   - Database
3. **Services** (Microservices)
   - 3rd Party Integrations
   - Web Application Integrations
4. **Functions** (Serverless)
 
### 2.3 Web Application Architecture
 
The components of a web application are divided into three layers, known as the **Three-Tier Architecture**:
 
| Layer | Description |
| :--- | :--- |
| **Presentation Layer** | UI process components that enable communication with the application and the system. Accessed by the client via the web browser and returned as HTML, JavaScript, and CSS. |
| **Application Layer** | Ensures that all client requests (web requests) are correctly processed. Various criteria are checked, such as authorization, privileges, and data passed on to the client. |
| **Data Layer** | Works closely with the application layer to determine exactly where the required data is stored and how it can be accessed. |
 
An example of a web application architecture:
 
![Web application architecture example](images/Pasted%20image%2020261127015318.png)
 
*Source: [Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)*
 
Some web servers can also run operating system calls and programs, like [IIS ISAPI](https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms525172(v=vs.90)) or [PHP-CGI](https://www.php.net/manual/en/install.unix.commandline.php).
 
### 2.4 Microservices
 
Microservices are **independent components** of the web application, in most cases programmed for one task only. For example, an online store can be decomposed into:
 
- Registration
- Search
- Payments
- Ratings
- Reviews
 
These components communicate with the client and with each other. Communication between microservices is **stateless** — request and response are independent — because data is **stored separately** from the respective microservices. Microservices are considered a [Service-Oriented Architecture (SOA)](https://en.wikipedia.org/wiki/Service-oriented_architecture): a collection of automated functions focused on a single business goal. Nevertheless, these microservices depend on each other.
 
Microservices can be written in **different programming languages** and still interact. They enable easier scaling and faster development, which encourages innovation and speeds up market delivery of new features. Benefits include:
 
- Agility
- Flexible scaling
- Easy deployment
- Reusable code
- Resilience
 
> [!TIP]
> This AWS [whitepaper](https://d1.awsstatic.com/whitepapers/microservices-on-aws.pdf) provides an excellent overview of microservice implementation.
 
### 2.5 Serverless
 
Cloud providers such as AWS, GCP, and Azure offer serverless architectures. These platforms provide application frameworks to build web applications without having to manage the servers themselves. The applications run in **stateless computing containers** (Docker, for example).
 
This gives a company the flexibility to build and deploy applications and services without managing infrastructure: all server management is done by the cloud provider, removing the need to provision, scale, and maintain the servers that run applications and databases.
 
> [!TIP]
> Read more about serverless computing and its use cases [here](https://aws.amazon.com/serverless).
 
### 2.6 Architecture Security
 
Understanding the architecture is essential from a security perspective:
 
- **Design flaws are expensive.** A web application may have all of its core functionality securely implemented, yet lack proper access control in its design (e.g., [Role-Based Access Control (RBAC)](https://en.wikipedia.org/wiki/Role-based_access_control)). Users may then access admin features not intended for them, or other users' private information. Fixing this requires a significant design change, which is usually costly and time-consuming.
- **Architecture shapes exploitation.** If, after exploiting a vulnerability and gaining control of the back end server, we cannot find the database, it may be hosted on a separate server. Finding only part of the data may indicate that several databases are in use.
 
This is why security must be considered at **every phase** of web application development, and penetration tests must be carried out throughout the development lifecycle.
 
---
 
## 3. Front End vs. Back End
 
The terms [front end and back end](https://en.wikipedia.org/wiki/Front_end_and_back_end) development, or [Full Stack](https://www.w3schools.com/whatis/whatis_fullstack.asp) development (both together), are becoming synonymous with web application development. However, they are very different: each refers to one side of the web application, and each functions and communicates in different areas.
 
### 3.1 Front End
 
The front end contains the components the user interacts with directly through the web browser (client-side). These components make up the source code of the web page and usually include `HTML`, `CSS`, and `JavaScript`, which are interpreted in real time by the browser.
 
![Front end components](images/Pasted%20image%2020261127020001.png)
 
It includes everything the user sees and interacts with:
 
- [HTML](https://www.w3schools.com/html/html_intro.asp) — the page's main elements, such as the title and text.
- [CSS](https://www.w3schools.com/css/css_intro.asp) — the design and animation of all elements.
- [JavaScript](https://www.w3schools.com/js/js_intro.asp) — the function each part of the page performs.
 
Modern front end components should adapt to any screen size and work in any browser on any device, in contrast to back end components, which are usually written for a specific platform or OS. A poorly optimized front end can make the entire application slow and unresponsive — users may blame the server or their internet connection when the issue lies entirely in the browser. This is why the front end must be optimized for most platforms, devices (including mobile!), and screen sizes.
 
Other front end development tasks include:
 
- Visual Concept Web Design
- User Interface (UI) design
- User Experience (UX) design
 
> [!TIP]
> To practice front end coding, use sites like [html-css-js.com](https://html-css-js.com/) and its [editor](https://htmlg.com/html-editor/). Paste the snippet below into the right-hand side, watch it render on the left, and play with formatting, headers, and colors to see the code change.
 
```html
<p><strong>Welcome to Hack The Box Academy</strong><strong></strong></p>
<p></p>
<p><em>This is some italic text.</em></p>
<p></p>
<p><span style="color: #0000ff;">This is some blue text.</span></p>
<p></p>
<p></p>
```
 
### 3.2 Back End
 
The back end drives all of the core functionality of the web application, executed on the back end server. It is the part we may never see or directly interact with — but without a back end, a website is just a collection of static pages.
 
There are four main back end components:
 
| Component | Description |
| :--- | :--- |
| **Back end Servers** | The hardware and operating system that host all other components, usually running `Linux`, `Windows`, or `Containers`. |
| **Web Servers** | Handle HTTP requests and connections. Examples: `Apache`, `NGINX`, `IIS`. |
| **Databases** | Store and retrieve the web application data. Relational: `MySQL`, `MSSQL`, `Oracle`, `PostgreSQL`. Non-relational: `NoSQL`, `MongoDB`. |
| **Development Frameworks** | Used to develop the core web application. Examples: `Laravel` (PHP), `ASP.NET` (C#), `Spring` (Java), `Django` (Python), `Express` (Node.js JavaScript). |
 
![Back-end server running Linux and Windows, connected to a web server (Apache, NGINX, IIS), web application (PHP, C#, Java), and database (MySQL, MS SQL, Oracle)](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/75/backend-server.jpg)
 
Each back end component can also be hosted on its own isolated server, or in isolated containers using services such as [Docker](https://www.docker.com). For example, the database can run in one container and the main web application in another, isolating each from vulnerabilities affecting the other. Separating each component into a dedicated server is also possible, though more resource-intensive and time-consuming to maintain — it depends on the business case and the application's design.
 
Main jobs performed by back end components:
 
- Develop the main logic and services of the back end
- Develop the main code and functionalities of the web application
- Develop and maintain the back end database
- Develop and implement libraries used by the web application
- Implement technical/business needs for the web application
- Implement the main [APIs](https://en.wikipedia.org/wiki/API) for front end communication
- Integrate remote servers and cloud services into the web application
 
---
 
## 4. HTML
 
The first and most dominant front end component is [HTML (HyperText Markup Language)](https://en.wikipedia.org/wiki/HTML). HTML is at the core of every web page: it contains the page's basic elements, including titles, forms, images, and more. The browser interprets these elements and displays them to the end user.
 
#### Example
 
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Page Title</title>
    </head>
    <body>
        <h1>A Heading</h1>
        <p>A Paragraph</p>
    </body>
</html>
```
 
This would display the following:
 
![Browser window with page title 'Page Title', heading 'A Heading', and paragraph 'A Paragraph'](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/75/web_apps_html_2.jpg)
 
#### HTML Structure
 
HTML elements are displayed in a **tree** form, similar to `XML` and other languages:
 
```text
document
 - html
   -- head
      --- title
   -- body
      --- h1
      --- p
```
 
Each element can contain other elements, while the main `html` tag contains all other elements on the page, under `document` — distinguishing HTML from documents written in other languages, such as XML.
 
Each HTML element is opened and closed with a tag that specifies its type (e.g., `<p>` for paragraphs), with the content placed between the tags. Tags may also hold the element's `id` or `class` (e.g., `<p id='para1'>` or `<p class='red-paragraphs'>`), which CSS needs to format the element properly. The tags and the content together make up the entire element.
 
#### Usage
 
- The `<head>` element usually contains elements that are not directly printed on the page, like the page title.
- All main page elements are located under `<body>`.
- The `<style>` element holds the page's CSS code.
- The `<script>` element holds the page's JavaScript code.
 
### 4.1 URL Encoding
 
An important HTML concept is [URL Encoding](https://en.wikipedia.org/wiki/Percent-encoding), or **percent-encoding**. For a browser to display a page's contents properly, it has to know the charset in use. In URLs, browsers can only use [ASCII](https://en.wikipedia.org/wiki/ASCII) encoding, which allows only alphanumeric characters and certain special characters. All other characters must be encoded.
 
URL encoding replaces unsafe ASCII characters with a `%` followed by **two hexadecimal digits**. For example, the single quote `'` is encoded as `%27`. URLs cannot contain spaces, which are replaced by either `+` or `%20`.
 
Common encodings:
 
| Character | Encoding |
| :---: | :---: |
| `space` | `%20` |
| `!` | `%21` |
| `"` | `%22` |
| `#` | `%23` |
| `$` | `%24` |
| `%` | `%25` |
| `&` | `%26` |
| `'` | `%27` |
| `(` | `%28` |
| `)` | `%29` |
 
A full character encoding table is available [here](https://www.w3schools.com/tags/ref_urlencode.ASP).
 
> [!TIP]
> Many online tools perform URL encoding/decoding, such as this [online tool](https://www.url-encode-decode.com). The web proxy [Burp Suite](https://portswigger.net/burp) also has a Decoder/Encoder to convert between various encodings.
 
### 4.2 Document Object Model (DOM)
 
Each of these elements is part of the [DOM (Document Object Model)](https://en.wikipedia.org/wiki/Document_Object_Model). The [World Wide Web Consortium (W3C)](https://www.w3.org) defines the DOM as:
 
> "The W3C Document Object Model (DOM) is a platform and language-neutral interface that allows programs and scripts to dynamically access and update the content, structure, and style of a document."
 
The DOM standard is separated into three parts:
 
- **Core DOM** — the standard model for all document types
- **XML DOM** — the standard model for XML documents
- **HTML DOM** — the standard model for HTML documents
 
From the tree view above, we can refer to DOM elements as `document.head` or `document.h1`, and so on.
 
Understanding the HTML DOM structure helps us locate each element on the page, view the source code of a specific element, and look for potential issues. HTML elements can be located by their **id**, **tag name**, or **class name**. This is also useful when leveraging front end vulnerabilities (like `XSS`) to manipulate existing elements or create new ones.
 
---
 
## 5. Cascading Style Sheets (CSS)
 
[CSS (Cascading Style Sheets)](https://www.w3.org/Style/CSS/Overview.en.html) is the stylesheet language used alongside HTML to format and style HTML elements. Like HTML, there are several versions of CSS; each new version introduces new capabilities for formatting elements, and browsers are updated to support them.
 
#### Example
 
At a fundamental level, CSS defines the style of each class or type of HTML element (e.g., `body` or `h1`), so that every matching element on the page is rendered as defined. This can include font family, font size, background color, text color, alignment, and more.
 
```css
body {
  background-color: black;
}
 
h1 {
  color: white;
  text-align: center;
}
 
p {
  font-family: helvetica;
  font-size: 10px;
}
```
 
This is why we set unique IDs or class names on certain HTML elements: so we can refer to them later in CSS or JavaScript.
 
#### Syntax
 
CSS defines the style of each HTML element or class between curly brackets `{}`, within which properties are defined with their values:
 
```css
element { property: value; }
```
 
Each HTML element has many properties that can be set through CSS, such as `height`, `position`, `border`, `margin`, `padding`, `color`, `text-align`, `font-size`, and hundreds more. Combined, they are used to design visually appealing web pages.
 
CSS can also drive advanced animations, from moving items to advanced 3D animations, using properties like `@keyframes`, `animation`, `animation-duration`, and `animation-direction`. You can read about and try them [here](https://www.w3schools.com/css/css3_animations.asp).
 
#### Usage
 
CSS is often used alongside JavaScript to make quick calculations, dynamically adjust the style of HTML elements, or create advanced animations based on keystrokes or mouse position. A good example is "Parallax Depth Cards" by Andy Merskin on [CodePen](https://codepen.io/andymerskin/pen/XNMWvQ).
 
Even though HTML and CSS are among the most basic cornerstones of web development, when used properly they can build visually stunning pages that make web applications much easier and more pleasant to use.
 
CSS can also be used with other languages, like `XML` or within `SVG` items, and in modern mobile development platforms to design entire mobile application UIs.
 
#### Frameworks
 
Some consider CSS difficult to develop, while others find it inefficient to manually style every HTML element on every page. This led to **CSS frameworks**: collections of stylesheets and designs that make it much faster to create attractive HTML elements. They are optimized for web applications, designed to work with JavaScript, and contain elements commonly required by modern web applications.
 
Common CSS frameworks:
 
- [Bootstrap](https://www.w3schools.com/bootstrap4/)
- [SASS](https://sass-lang.com/)
- [Foundation](https://en.wikipedia.org/wiki/Foundation_(framework))
- [Bulma](https://bulma.io/)
- [Pure](https://purecss.io/)
 
---
 
## 6. JavaScript
 
[JavaScript](https://en.wikipedia.org/wiki/JavaScript) is one of the most used languages in the world, mostly for web and mobile development. It usually runs on the front end, executed within the browser, but there are also back end implementations used to develop entire web applications, like [Node.js](https://nodejs.org/en/about/).
 
While `HTML` and `CSS` are mainly in charge of how a page **looks**, `JavaScript` controls the **functionality** the front end requires. Without JavaScript, a web page would be mostly static, with little functionality or interactivity.
 
#### Example
 
Within the page source, JavaScript code is loaded with the `<script>` tag:
 
```html
<script type="text/javascript">
  // JavaScript code
</script>
```
 
A page can also load remote JavaScript code with `src` and the script's link:
 
```html
<script src="./script.js"></script>
```
 
A basic example of JavaScript on a web page:
 
```javascript
document.getElementById("button1").innerHTML = "Changed Text!";
```
 
This changes the content of the `button1` HTML element. When linked to a button click, it would do the following:
 
> Original Text → **Changed Text!**
 
> [!TIP]
> As with HTML, there are many sites to experiment with JavaScript. One example is [JSFiddle](https://jsfiddle.net/), which can test JavaScript, CSS, and HTML and save code snippets. JavaScript is an advanced language, and its syntax is not as simple as HTML or CSS.
 
#### Usage
 
Most web applications rely heavily on JavaScript to drive their functionality, such as:
 
- Updating the page view in real time
- Dynamically updating content in real time
- Accepting and processing user input
 
JavaScript is also used to automate complex processes and perform HTTP requests to interact with back end components, sending and retrieving data through technologies like [Ajax](https://en.wikipedia.org/wiki/Ajax_(programming)).
 
It is also often used alongside CSS to drive advanced animations that would not be possible with CSS alone. Whenever we visit an interactive, dynamic page with visually appealing animations, we are seeing JavaScript running in our browser.
 
All modern browsers have **JavaScript engines** that execute code on the client-side without relying on the back end webserver to update the page, making JavaScript a very fast way to run a large number of processes.
 
#### Frameworks
 
As web applications become more advanced, building them from scratch in pure JavaScript becomes inefficient. JavaScript frameworks improve the development experience by:
 
- Introducing libraries that make it simple to recreate advanced functionality, like user login and registration.
- Introducing new technologies based on existing ones, like dynamically changing HTML instead of static HTML.
 
These platforms either use JavaScript directly or use an implementation that compiles into JavaScript.
 
Common front end JavaScript frameworks:
 
- [Angular](https://www.w3schools.com/angular/angular_intro.asp)
- [React](https://www.w3schools.com/react/react_intro.asp)
- [Vue](https://www.w3schools.com/whatis/whatis_vue.asp)
- [jQuery](https://www.w3schools.com/jquery/)
 
A listing and comparison of common JavaScript frameworks is available [here](https://en.wikipedia.org/wiki/Comparison_of_JavaScript_frameworks).
 
---
 
## 7. Front End Vulnerabilities
 
All the front end components covered so far are interacted with on the **client-side**. If they are attacked, they do not pose a direct threat to the core back end and usually will not cause permanent damage. However, because they execute on the client-side, they put the **end user** at risk if they contain vulnerabilities. If a front end vulnerability is leveraged against admin users, it can result in unauthorized access, access to sensitive data, service disruption, and more.
 
Although most web application penetration testing focuses on back end components, it is important to also test the front end: these vulnerabilities can sometimes grant access to sensitive functionality (e.g., an admin panel), which may lead to compromising the entire server.
 
### 7.1 Sensitive Data Exposure
 
[Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure) refers to sensitive data being available in clear text to the end user. It is usually found in the **source code** (page source) on the front end. This is the HTML source of the application — not to be confused with back end code, which is typically only accessible on the server.
 
To view any website's page source:
 
- Right-click the page and select **View Page Source**, which opens a new tab with a URL like `view-source:https://www.google.com/`.
- If the developer disabled right-clicking, press `Ctrl + U`, or view the source through a web proxy such as **Burp Suite**.
 
In the page source we can see the `HTML`, `JavaScript`, and external links.
 
![Google page source](images/Pasted%20image%2020261127020514.png)
 
Sometimes we may find login **credentials**, **hashes**, or other sensitive data hidden in comments in the page source or in imported external JavaScript. Other sensitive information may include exposed links, directories, or user information — all of which can be leveraged to further our access within the web application or its supporting infrastructure (webserver, database server, etc.).
 
> [!IMPORTANT]
> One of the first things to do when assessing a web application is to review its page source for "low-hanging fruit", such as exposed credentials or hidden links.
 
#### Example
 
At first glance, this login form looks ordinary:
 
![Login form](images/Pasted%20image%2020261127020544.png)
 
Looking at the page source:
 
```html
<form action="action_page.php" method="post">
    <div class="container">
        <label for="uname"><b>Username</b></label>
        <input type="text" required>
 
        <label for="psw"><b>Password</b></label>
        <input type="password" required>
 
        <!-- TODO: remove test credentials test:test -->
 
        <button type="submit">Login</button>
    </div>
</form>
</html>
```
 
The developers left a comment containing test credentials:
 
```html
<!-- TODO: remove test credentials test:test -->
```
 
The comment is a reminder to remove the test credentials. Since it has not been removed, the credentials may still be valid.
 
Although login credentials in developer comments are not very common, the source code can reveal other valuable information, such as test pages or directories, debugging parameters, or hidden functionality. Various automated tools can scan page source code to identify potential paths, directories, and other sensitive information. This information can give us further access to the web application and help us attack back end components to gain control over the server.
 
#### Prevention
 
- The front end source code should contain **only** the code needed for the application to work, with no unnecessary code or comments.
- Review the code visible to end users through the page source, or run it through tools that check for exposed information.
- Classify data types within the source code and apply controls on what can or cannot be exposed client-side.
- Review client-side code to ensure no unnecessary comments or hidden links are left behind.
- Consider JavaScript **packing** or **obfuscation** to reduce the chance of exposing sensitive data through JavaScript. These techniques may prevent automated tools from locating such data.
 
### 7.2 HTML Injection
 
Another major aspect of front end security is **validating and sanitizing user input**. In many cases, this is done on the back end. However, some user input never reaches the back end and is processed and rendered entirely on the front end. Therefore, it is critical to validate and sanitize user input on **both** the front end and the back end.
 
[HTML injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/03-Testing_for_HTML_Injection) occurs when **unfiltered user input is displayed on the page**. This can happen either by retrieving previously submitted code (e.g., a user comment stored in the back end database) or by directly displaying unfiltered user input through JavaScript on the front end.
 
When a user fully controls how their input is displayed, they can submit HTML code that the browser renders as part of the page. Impacts include:
 
- **Credential phishing** — injecting malicious HTML, like an external login form, to trick users into sending their credentials to a malicious server.
- **Web page defacing** — injecting HTML to change the page's appearance, insert malicious ads, or completely change the page, potentially causing severe reputational damage to the company.
 
#### Example
 
A basic page with a single button, "Click to enter your name". When clicked, it prompts for a name and displays it as "Your name is ...".
 
If no input sanitization is in place, this is an easy target for **HTML Injection** and **Cross-Site Scripting (XSS)**. The page source shows the input is displayed directly, with no sanitization:
 
```html
<!DOCTYPE html>
<html>
<body>
    <button onclick="inputFunction()">Click to enter your name</button>
    <p id="output"></p>
 
    <script>
        function inputFunction() {
            var input = prompt("Please enter your name", "");
 
            if (input != null) {
                document.getElementById("output").innerHTML = "Your name is " + input;
            }
        }
    </script>
</body>
</html>
```
 
To test for HTML injection, input a small HTML snippet as the name and check whether it renders as part of the page. For example, code that changes the page's background image:
 
```html
<style> body { background-image: url('https://academy.hackthebox.com/images/logo.svg'); } </style>
```
 
> [!NOTE]
> In this example everything happens on the front end, so refreshing the page resets everything back to normal.
 
---
 
## 8. Securing Front/Back End
 
Even though in most cases we will not have access to back end code to analyze its functions and structure, that does not make the application invulnerable. It can still be exploited, for example through **injection attacks**.
 
Suppose a search function does not process queries correctly. We could manipulate the queries to gain unauthorized access to database data ([SQL injection](https://www.w3schools.com/sql/sql_injection.asp)) or even execute operating system commands through the application ([Command Injection](https://owasp.org/www-community/attacks/Command_Injection)).
 
| Approach | Description |
| :--- | :--- |
| [Whitebox Pentesting](https://en.wikipedia.org/wiki/White-box_testing) | With full access to the source code (e.g., front end components), we can perform a code review to find vulnerabilities. |
| [Blackbox Pentesting](https://en.wikipedia.org/wiki/Black-box_testing) | Back end source code is stored on the server, so by default we have no access to it and must test from the outside. |
 
Some web applications are open source, so we likely have access to their code. Vulnerabilities such as [Local File Inclusion (LFI)](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion) may also let us retrieve source code from the back end server. With the source in hand, we can review back end components to understand how the application works, find sensitive data (such as passwords), and identify vulnerabilities that would be hard or impossible to find otherwise.
 
### 8.1 Top 20 Developer Mistakes
 
The top 20 most common mistakes web developers make, essential knowledge for penetration testers:
 
| No. | Mistake |
| :---: | :--- |
| 1 | Permitting Invalid Data to Enter the Database |
| 2 | Focusing on the System as a Whole |
| 3 | Establishing Personally Developed Security Methods |
| 4 | Treating Security to be Your Last Step |
| 5 | Developing Plain Text Password Storage |
| 6 | Creating Weak Passwords |
| 7 | Storing Unencrypted Data in the Database |
| 8 | Depending Excessively on the Client Side |
| 9 | Being Too Optimistic |
| 10 | Permitting Variables via the URL Path Name |
| 11 | Trusting third-party code |
| 12 | Hard-coding backdoor accounts |
| 13 | Unverified SQL injections |
| 14 | Remote file inclusions |
| 15 | Insecure data handling |
| 16 | Failing to encrypt data properly |
| 17 | Not using a secure cryptographic system |
| 18 | Ignoring layer 8 |
| 19 | Review user actions |
| 20 | Web Application Firewall misconfigurations |
 
### 8.2 OWASP Top 10
 
These mistakes lead to the [OWASP Top 10](https://owasp.org/www-project-top-ten/) vulnerabilities for web applications:
 
| No. | Vulnerability |
| :---: | :--- |
| 1 | Broken Access Control |
| 2 | Cryptographic Failures |
| 3 | Injection |
| 4 | Insecure Design |
| 5 | Security Misconfiguration |
| 6 | Vulnerable and Outdated Components |
| 7 | Identification and Authentication Failures |
| 8 | Software and Data Integrity Failures |
| 9 | Security Logging and Monitoring Failures |
| 10 | Server-Side Request Forgery (SSRF) |
 
It is important to become familiar with these flaws, as they form the basis of many issues in web and even non-web security. As pentesters, we must be able to competently **identify**, **exploit**, and **explain** these vulnerabilities to our clients.
 
