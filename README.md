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
- [9. Repeating Requests](#9-repeating-requests)
  - [9.1 Proxy History](#91-proxy-history)
  - [9.2 Repeating Requests in Burp and ZAP](#92-repeating-requests-in-burp-and-zap)
- [10. Encoding/Decoding](#10-encodingdecoding)
  - [10.1 URL Encoding](#101-url-encoding)
  - [10.2 Decoding](#102-decoding)
  - [10.3 Encoding](#103-encoding)
- [11. Burp Intruder](#11-burp-intruder)
  - [11.1 Target](#111-target)
  - [11.2 Positions](#112-positions)
  - [11.3 Payloads](#113-payloads)
  - [11.4 Settings](#114-settings)
  - [11.5 Attack](#115-attack)
- [12. ZAP Fuzzer](#12-zap-fuzzer)
  - [12.1 Fuzz](#121-fuzz)
  - [12.2 Payloads](#122-payloads)
  - [12.3 Processors](#123-processors)
  - [12.4 Options](#124-options)
  - [12.5 Start](#125-start)
- [13. Burp Scanner](#13-burp-scanner)
  - [13.1 Target Scope](#131-target-scope)
  - [13.2 Crawler](#132-crawler)
  - [13.3 Passive Scanner](#133-passive-scanner)
  - [13.4 Active Scanner](#134-active-scanner)
  - [13.5 Reporting](#135-reporting)
- [14. ZAP Scanner](#14-zap-scanner)
  - [14.1 Spider](#141-spider)
  - [14.2 Passive Scanner](#142-passive-scanner)
  - [14.3 Active Scanner](#143-active-scanner)
  - [14.4 Reporting](#144-reporting)
- [15. Web Reconnaissance](#15-web-reconnaissance)
  - [15.1 Types of Reconnaissance](#151-types-of-reconnaissance)
  - [15.2 Active Reconnaissance](#152-active-reconnaissance)
  - [15.3 Passive Reconnaissance](#153-passive-reconnaissance)
- [16. WHOIS](#16-whois)
  - [16.1 History of WHOIS](#161-history-of-whois)
  - [16.2 Why WHOIS Matters for Web Recon](#162-why-whois-matters-for-web-recon)
  - [16.3 Scenarios](#163-scenarios)
 
---
 
## 1. Introduction
 
Web applications are interactive applications that run on web browsers. They usually adopt a **client-server architecture** to run and handle interactions. They typically have:
 
- **Front end components**: the website interface, or "what the user sees", running on the client-side (browser).
- **Back end components**: the web application source code, running on the server-side (back end server/databases).
 
This allows organizations to host powerful applications with near-complete real-time control over their design and functionality while being accessible worldwide. Typical examples include online email services like Gmail, online retailers like Amazon, and online word processors like Google Docs.
 
Web applications are not exclusive to giant providers like Google or Microsoft. They can be developed by any web developer and hosted on any common hosting service. This is why today there are millions of web applications on the internet, with billions of users interacting with them every day.
 
### 1.1 Web Applications vs. Websites
 
In the past, we interacted with websites that were **static** and could not be changed in real time. Traditional websites were statically created to present specific information, which would not change with user interaction. To change the content, developers had to edit the corresponding page manually. These static pages contain no functions and therefore produce no real-time changes. This type of website is known as **Web 1.0**.
 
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
 
- **Front end**: usually interpreted and executed on the client-side (browser).
- **Back end**: usually compiled, interpreted, and executed by the hosting server.
 
When a client visits the web application's URL (e.g., `https://www.acme.local`), the server serves the main web application interface (`UI`). When the user clicks a button or requests a specific function, the browser sends an **HTTP request** to the server, which interprets it and performs the necessary task(s) (logging the user in, adding an item to the shopping cart, browsing to another page, etc.). Once the server has the required data, it sends the result back to the client's browser, which displays it in a human-readable way.
 
> [!NOTE]
> The Hack The Box Academy itself is a web application, developed and hosted by Hack The Box (webserver), which we access and interact with using our web browser (client).
 
Even though most web applications use a client-server front/back end architecture, there are many design implementations.
 
#### One Server
 
The entire web application (or even several web applications) and all their components, including the database, are hosted on a **single server**. This design is straightforward and easy to implement, but it is also the **riskiest**.
 
- If any web application hosted on the server is compromised, **all** web applications' data is compromised: an "*all eggs in one basket*" approach.
- If the webserver goes down for any reason, all hosted web applications become inaccessible until the issue is resolved.
 
#### Many Servers - One Database
 
The database is separated onto its own **database server**, and the web applications' hosting servers access it to store and retrieve data. It can be many-servers-to-one-database or one-server-to-one-database, as long as the database is on its own server.
 
This model allows several web applications to access the same data without syncing it between them. The web applications can be replicas of one main application (primary/backup) or separate applications that share common data.
 
The main security advantage is **segmentation**: each main component is hosted separately.
 
- If one webserver is compromised, the others are not directly affected.
- If the database is compromised (e.g., through SQL injection), the web application itself is not directly affected.
 
> [!IMPORTANT]
> Access control measures are still required after segmentation, such as limiting each web application's access to only the data it needs to function.
 
#### Many Servers - Many Databases
 
Builds on the previous model, but within the database server, **each web application's data is hosted in a separate database**. Each web application can only access its private data and the common data shared across applications. Each database can also be hosted on its own database server.
 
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
 
Some web servers can also run operating system calls and programs, like [IIS ISAPI](https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms525172(v=vs.90)) or [PHP-CGI](https://www.php.net/manual/en/install.unix.commandline.php).
 
### 2.4 Microservices
 
Microservices are **independent components** of the web application, in most cases programmed for one task only. For example, an online store can be decomposed into:
 
- Registration
- Search
- Payments
- Ratings
- Reviews
 
These components communicate with the client and with each other. Communication between microservices is **stateless** (request and response are independent) because data is **stored separately** from the respective microservices. Microservices are considered a [Service-Oriented Architecture (SOA)](https://en.wikipedia.org/wiki/Service-oriented_architecture): a collection of automated functions focused on a single business goal. Nevertheless, these microservices depend on each other.
 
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
 
It includes everything the user sees and interacts with:
 
- [HTML](https://www.w3schools.com/html/html_intro.asp): the page's main elements, such as the title and text.
- [CSS](https://www.w3schools.com/css/css_intro.asp): the design and animation of all elements.
- [JavaScript](https://www.w3schools.com/js/js_intro.asp): the function each part of the page performs.
 
Modern front end components should adapt to any screen size and work in any browser on any device, in contrast to back end components, which are usually written for a specific platform or OS. A poorly optimized front end can make the entire application slow and unresponsive; users may blame the server or their internet connection when the issue lies entirely in the browser. This is why the front end must be optimized for most platforms, devices (including mobile!), and screen sizes.
 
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
 
The back end drives all of the core functionality of the web application, executed on the back end server. It is the part we may never see or directly interact with, but without a back end, a website is just a collection of static pages.
 
There are four main back end components:
 
| Component | Description |
| :--- | :--- |
| **Back end Servers** | The hardware and operating system that host all other components, usually running `Linux`, `Windows`, or `Containers`. |
| **Web Servers** | Handle HTTP requests and connections. Examples: `Apache`, `NGINX`, `IIS`. |
| **Databases** | Store and retrieve the web application data. Relational: `MySQL`, `MSSQL`, `Oracle`, `PostgreSQL`. Non-relational: `NoSQL`, `MongoDB`. |
| **Development Frameworks** | Used to develop the core web application. Examples: `Laravel` (PHP), `ASP.NET` (C#), `Spring` (Java), `Django` (Python), `Express` (Node.js JavaScript). |
 
Each back end component can also be hosted on its own isolated server, or in isolated containers using services such as [Docker](https://www.docker.com). For example, the database can run in one container and the main web application in another, isolating each from vulnerabilities affecting the other. Separating each component into a dedicated server is also possible, though more resource-intensive and time-consuming to maintain; it depends on the business case and the application's design.
 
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
 
Each element can contain other elements, while the main `html` tag contains all other elements on the page, under `document`, distinguishing HTML from documents written in other languages, such as XML.
 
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
 
- **Core DOM**: the standard model for all document types
- **XML DOM**: the standard model for XML documents
- **HTML DOM**: the standard model for HTML documents
 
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
 
[Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure) refers to sensitive data being available in clear text to the end user. It is usually found in the **source code** (page source) on the front end. This is the HTML source of the application, not to be confused with back end code, which is typically only accessible on the server.
 
To view any website's page source:
 
- Right-click the page and select **View Page Source**, which opens a new tab with a URL like `view-source:https://www.google.com/`.
- If the developer disabled right-clicking, press `Ctrl + U`, or view the source through a web proxy such as **Burp Suite**.
 
In the page source we can see the `HTML`, `JavaScript`, and external links.
 
Sometimes we may find login **credentials**, **hashes**, or other sensitive data hidden in comments in the page source or in imported external JavaScript. Other sensitive information may include exposed links, directories, or user information, all of which can be leveraged to further our access within the web application or its supporting infrastructure (webserver, database server, etc.).
 
> [!IMPORTANT]
> One of the first things to do when assessing a web application is to review its page source for "low-hanging fruit", such as exposed credentials or hidden links.
 
#### Example
 
At first glance, this login form looks ordinary.
 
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
 
- **Credential phishing**: injecting malicious HTML, like an external login form, to trick users into sending their credentials to a malicious server.
- **Web page defacing**: injecting HTML to change the page's appearance, insert malicious ads, or completely change the page, potentially causing severe reputational damage to the company.
 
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
 
---
 
## 9. Repeating Requests
 
In the previous sections, we bypassed the input validation to send a non-numeric input and reach command injection on the remote server. To repeat the same process with a different command, we would have to intercept the request again, provide a different payload, forward it again, and finally check the browser for the result.
 
Doing this for every command would take forever when enumerating a system, as each command requires 5–6 steps. For repetitive tasks like this, we can use **request repeating** to make the process significantly easier.
 
Request repeating lets us resend any web request that has already gone through the web proxy. We can make quick changes to the request before sending it, then get the response inside our tools, without intercepting and modifying each request.
 
### 9.1 Proxy History
 
To start, we can view the HTTP request history in Burp at (`Proxy>HTTP History`).
 
In ZAP HUD, it is in the bottom **History** pane, or in ZAP's main UI at the bottom **History** tab.
 
Both tools provide filtering and sorting options for the request history, which helps when dealing with a huge number of requests and looking for a specific one. Try the filters in both tools.
 
> [!NOTE]
> Both tools also keep a **WebSockets history**, which shows all connections the web application initiates even after it has loaded, such as asynchronous updates and data fetching. WebSockets can be useful in advanced web penetration testing and are out of the scope of this module.
 
Clicking any request in the history of either tool shows its details.
 
> [!TIP]
> ZAP only shows the final/modified request that was sent, while Burp lets us examine both the original and the modified request. If a request was edited, the pane header reads `Original Request`; click it and select `Edited Request` to see the final request that was sent.
 
### 9.2 Repeating Requests in Burp and ZAP
 
#### Burp
 
Once we locate the request we want to repeat, we press `Ctrl + R` to send it to the **Repeater** tab, then either navigate to Repeater or press `Ctrl + Shift + R` to go there directly. In Repeater, we click **Send** to send the request.
 
#### ZAP
 
In ZAP, we right-click the request and select **Open/Resend with Request Editor**, which opens the request editor window, where the **Send** button resends the request.
 
The **Method** drop-down menu lets us quickly switch the request to any other HTTP method.
 
> [!TIP]
> By default, ZAP's Request Editor shows the request and response in different tabs. Use the display buttons to change how they are organized; choose the options shown in the screenshot to match the layout above.
 
---
 
## 10. Encoding/Decoding
 
As we modify and send custom HTTP requests, we may need to perform various types of encoding and decoding to interact with the web server properly. Both tools have built-in encoders that help us quickly encode and decode text.
 
### 10.1 URL Encoding
 
Our request data must be URL-encoded and our request headers correctly set; otherwise, the server may respond with an error. This is why encoding and decoding become essential as we modify and repeat web requests.
 
Key characters we need to encode:
 
| Character | Why it must be encoded |
| :---: | :--- |
| `space` | May indicate the end of the request data |
| `&` | Otherwise interpreted as a parameter delimiter |
| `#` | Otherwise interpreted as a fragment identifier |
 
- **Burp:** in Repeater, select the text, right-click, and choose (`Convert Selection>URL>URL-encode key characters`), or select the text and press `Ctrl + U`. Burp can also URL-encode as we type if we enable that option in the right-click menu.
- **ZAP:** automatically URL-encodes all request data in the background before sending it, even though we may not see it explicitly.
 
There are other types of URL encoding, such as **Full URL-Encoding** or **Unicode URL encoding**, which can be helpful for requests with many special characters.
 
### 10.2 Decoding
 
While URL encoding is key to HTTP requests, it is not the only type of encoding we will encounter. It is very common for web applications to encode their data, so we should be able to quickly decode it to examine its original content. Common formats include:
 
- HTML
- Unicode
- Base64
- ASCII hex
 
- **Burp:** use the **Decoder** tab to paste encoded text and decode it (e.g., `Decode as > Base64`). Newer versions also include **Burp Inspector**, which shows decoded values directly in Proxy and Repeater when we select text.
- **ZAP:** use the **Encode/Decode/Hash** tool (`Ctrl + E`), which automatically shows the decoded value in several formats.
 
#### Example
 
A cookie encoded in Base64:
 
```text
eyJ1c2VybmFtZSI6Imd1ZXN0IiwgImlzX2FkbWluIjpmYWxzZX0=
```
 
Decodes to:
 
```json
{"username":"guest", "is_admin":false}
```
 
> [!TIP]
> Burp Decoder can decode several layers in sequence: decode once, then decode the output again in the new pane until we reach the original value.
 
### 10.3 Encoding
 
Once we decode a value, we can modify it and encode it again in the same format, then use it in our request. Using the example above, changing the user to `admin` and setting `is_admin` to `true`:
 
```json
{"username":"admin", "is_admin":true}
```
 
Base64-encoded:
 
```text
eyJ1c2VybmFtZSI6ImFkbWluIiwgImlzX2FkbWluIjp0cnVlfQ==
```
 
We can then replace the original cookie value in Repeater/Request Editor with the new one and resend the request, testing whether the application trusts client-side data.
 
---
 
## 11. Burp Intruder
 
Besides the web proxy itself, Burp and ZAP provide features that are essential for web application penetration testing. Two of the most important are **web fuzzers** and **web scanners**. The built-in web fuzzers work as fuzzing, enumeration, and brute-forcing tools, and can replace many CLI-based fuzzers such as `ffuf`, `dirbuster`, `gobuster`, and `wfuzz`.
 
Burp's web fuzzer is **Burp Intruder**, which can fuzz pages, directories, subdomains, parameter values, and much more. Although it is far more advanced than most CLI-based fuzzers, the free **Community** version is throttled to **1 request per second**, which is extremely slow compared to CLI tools that can usually reach around 10k requests per second. This is why the free version is only useful for short queries. The **Pro** version has unlimited speed, rivaling common fuzzing tools, which together with Intruder's features makes it one of the best web fuzzing and brute-forcing tools.
 
### 11.1 Target
 
Start Burp and its pre-configured browser, then visit the target web application. Locate the request in the proxy history, right-click it, and select **Send to Intruder**, or press `Ctrl + I`.
 
Go to Intruder by clicking its tab or pressing `Ctrl + Shift + I`.
 
The **Target** text box shows the details of the target we will fuzz, populated from the request we sent to Intruder.
 
### 11.2 Positions
 
**Positions** is where we place the payload position pointer: the point where words from our wordlist are inserted and iterated over. We will fuzz web directories, similar to `ffuf` or `gobuster`.
 
To check whether a directory exists, we fuzz `GET /DIRECTORY/`: existing pages return `200 OK`, otherwise we get `404 NOT FOUND`. So we select `DIRECTORY` as the payload position, either by wrapping it with `§` or by selecting the word and clicking **Add §**.
 
> [!NOTE]
> Leave the two extra empty lines at the end of the request; otherwise, the server may return an error response.
 
### 11.3 Payloads
 
In the **Payloads** section, we choose and customize our payloads/wordlists. Each line of the wordlist is placed and tested one by one at the payload position chosen earlier. There are four main things to configure:
 
- Payload Position & Payload Type
- Payload Configuration
- Payload Processing
- Payload Encoding
 
#### Payload Position & Payload Type
 
The payload set identifies the payload number, depending on the attack type and the number of payload positions.
 
Here we have only one payload position, since we chose the **Sniper** attack type with one position. With **Cluster Bomb** and several positions, we would get more payload sets, each with its own options. We select `1 - DIRECTORY`.
 
Next, we select the **Payload Type**. Examples:
 
| Payload Type | Description |
| :--- | :--- |
| `Simple List` | The most basic type. We provide a wordlist, and Intruder iterates over each line. |
| `Runtime file` | Like `Simple List`, but loads line by line as the attack runs, avoiding excessive memory usage. |
| `Character Substitution` | We specify characters and their replacements, and Intruder tries all possible permutations. |
 
Many other payload types exist, several of which can build custom wordlists for each attack. See [Burp Intruder payload types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types). Here we use a basic `Simple List`.
 
#### Payload Configuration
 
The **Payload Configuration** differs for each payload type. For a `Simple List`, we create or load a wordlist: click **Add** to build it item by item, or, more commonly, click **Load** and select a file.
 
We select `/opt/useful/seclists/Discovery/Web-Content/common.txt`, and Intruder loads all of its lines into the table.
 
Additional wordlists or manually added items are appended to the same list, which lets us combine wordlists or build custom ones. Burp Pro also offers built-in wordlists via the **Add from list** option.
 
> [!TIP]
> For very large wordlists, use `Runtime file` instead of `Simple List`, so Intruder does not load the entire wordlist in advance, which can exhaust memory.
 
#### Payload Processing
 
**Payload Processing** applies rules to the loaded wordlist, such as appending an extension to each item or filtering items by specific criteria.
 
Let's add a rule that skips any line starting with `.`: click **Add**, select **Skip if matches regex**, and provide the pattern `^\..*$`.
 
The rule is added and enabled.
 
#### Payload Encoding
 
The last option, **Payload Encoding**, enables or disables payload URL-encoding. We leave it enabled.
 
### 11.4 Settings
 
The **Settings** tab lets us customize attack options. For example, we can set **Number of retries on network failure** and **Pause before retry** to `0`.
 
**Grep - Match** flags requests based on their responses. Since we only care about `200 OK` responses, we enable it, click **Clear** to empty the list, type `200 OK`, and click **Add**. We also disable **Exclude HTTP Headers**, since what we are looking for is in the HTTP header.
 
**Grep - Extract** is useful when responses are long and we only care about a specific part of them. We are only looking for `200 OK`, regardless of content, so we do not use it here.
 
More options are described in the [Burp Intruder documentation](https://portswigger.net/burp/documentation/desktop/tools/intruder/getting-started).
 
> [!NOTE]
> The **Resource Pool** tab in the right-side vertical bar sets how many network resources Intruder will use, which can help with very large attacks. We leave it at its defaults.
 
### 11.5 Attack
 
With everything set up, click **Start Attack** and wait for it to finish. In the free **Community** version, attacks are very slow and take a long time with longer wordlists.
 
First, notice that all lines starting with `.` were skipped.
 
The `200 OK` column shows requests that matched our grep value; clicking it sorts matches to the top. We can also sort by `Status` or `Length`. Once the attack finishes, we get one hit: `/admin/`.
 
We can then manually visit `http://SERVER_IP:PORT/admin/` to confirm it exists.
 
Intruder can be used for any type of web fuzzing and brute-forcing, including password brute-forcing and fuzzing PHP parameters. It can even perform **password spraying** against applications that use Active Directory (AD) authentication, such as Outlook Web Access (OWA), SSL VPN portals, Remote Desktop Services (RDS), Citrix, and custom web applications. However, as the free version is heavily throttled, the next section covers ZAP's fuzzer, which has no paid tier.
 
---
 
## 12. ZAP Fuzzer
 
ZAP's fuzzer is called **ZAP Fuzzer**. It is powerful for fuzzing web endpoints, although it lacks some features of Burp Intruder. However, ZAP Fuzzer does **not throttle** fuzzing speed, which makes it much more useful than Burp's free Intruder.
 
In this section, we replicate the Burp Intruder attack with ZAP Fuzzer for an "apples to apples" comparison.
 
### 12.1 Fuzz
 
Visit the target URL to capture a sample request. Since we are fuzzing directories, visit `http://SERVER_IP:PORT/test/` so we can later place the fuzzing location on `test`. Locate the request in the proxy history, right-click it, and select (`Attack>Fuzz`) to open the **Fuzzer** window.
 
The main options to configure are:
 
- Fuzz Location
- Payloads
- Processors
- Options
 
Selecting the fuzz location (`test`) and adding it places a **green** marker on it and opens the **Payloads** window.
 
### 12.2 Payloads
 
ZAP Fuzzer payloads are similar in concept to Intruder's, though less advanced. Clicking **Add** lets us choose from 8 payload types, including:
 
| Payload Type | Description |
| :--- | :--- |
| `File` | Select a payload wordlist from a file. |
| `File Fuzzers` | Select wordlists from built-in wordlist databases. |
| `Numberzz` | Generate sequences of numbers with custom increments. |
 
A big advantage of ZAP Fuzzer is its **built-in wordlists**, so we do not have to provide our own. More databases can be installed from the **ZAP Marketplace**. We select `File Fuzzers` as the **Type**, then the first wordlist from `dirbuster`.
 
Clicking **Add** adds the wordlist, which we can inspect with **Modify**.
 
### 12.3 Processors
 
We may also want to process each word in the payload wordlist. Available processors include:
 
- Base64 Decode/Encode
- MD5 Hash
- Postfix String
- Prefix String
- SHA-1/256/512 Hash
- URL Decode/Encode
- Script
 
There is a variety of encoders and hashing algorithms. `Prefix String` and `Postfix String` add a custom string before or after the payload, and `Script` runs a custom script on every payload before it is used in the attack.
 
We select the **URL Encode** processor so the payload is properly encoded and avoids server errors if it contains special characters. **Generate Preview** shows how the final payload will look in the request.
 
Click **Add** to add the processor, then **OK** in the processors and payloads windows to close them.
 
### 12.4 Options
 
As with Intruder, we can set a few fuzzer options. For example, setting **Concurrent Scanning Threads per Scan** to `20` makes the scan run very quickly.
 
The number of threads may be limited by how much processing power we want to use or how many connections the server allows.
 
We can also choose the order in which payloads are run:
 
| Strategy | Behavior |
| :--- | :--- |
| `Depth first` | Tries all words from the wordlist on one payload position before moving to the next (e.g., all passwords for one user before the next user). |
| `Breadth first` | Runs each word on all payload positions before moving to the next word (e.g., one password for all users before the next password). |
 
### 12.5 Start
 
With everything configured, click **Start Fuzzer**. We can sort the results by the **Response** code, since we only care about `200` responses.
 
We got one `200` hit with the `skills` payload, meaning the `/skills/` directory exists and is accessible. Clicking the request shows its details.
 
Other fields may indicate a hit depending on the attack scenario:
 
- **Size Resp. Body**: a different size may indicate a different page.
- **RTT**: useful for attacks like **time-based SQL injection**, detected by a delay in the server response.
 
---
 
## 13. Burp Scanner
 
An essential feature of web proxy tools is their web scanners. Burp Suite includes **Burp Scanner**, a powerful scanner for various types of web vulnerabilities. It uses a **Crawler** to build the website structure and a **Scanner** for passive and active scanning.
 
> [!IMPORTANT]
> Burp Scanner is a **Pro-only** feature and is not available in the free Community version. Given its wide scope and advanced features, it is an enterprise-level tool, so it is expected to be paid.
 
### 13.1 Target Scope
 
There are three ways to start a scan in Burp:
 
1. Start a scan on a specific request from Proxy History
2. Start a new scan on a set of targets
3. Start a scan on items in scope
 
To scan a specific request from Proxy History, right-click it and select **Scan** to configure the scan before running it, or **Passive/Active Scan** to start it quickly with default settings.
 
We can also click **New Scan** on the **Dashboard** tab to configure a scan on a set of custom targets. Instead of building one from scratch, we can use the **Target Scope** to define what is included/excluded. The Target Scope works with all Burp features, and Burp can be limited to in-scope items to save resources by ignoring out-of-scope URLs.
 
(`Target>Site map`) lists all directories and files Burp has detected in requests that went through its proxy.
 
To add an item to the scope, right-click it and select **Add to scope**.
 
> [!NOTE]
> When adding the first item to the scope, Burp offers to restrict its features to in-scope items only and ignore anything out of scope.
 
We may also need to exclude items whose scanning could be dangerous or end our session, like a **logout** function. Right-click an in-scope item and select **Remove from scope**. (`Target>Scope`) shows the scope details, where we can add/remove items and use **advanced scope control** to include/exclude regex patterns.
 
### 13.2 Crawler
 
With the scope ready, go to **Dashboard** and click **New Scan**; the scan is automatically populated with in-scope items.
 
Burp offers two options: **Crawl and Audit** and **Crawl**. A web crawler navigates a website by following links in its pages, accessing forms, and examining the requests it makes, building a comprehensive map of the site. At the end, Burp shows a map of the target with all publicly accessible data in one place. **Crawl and Audit** runs the scanner after the crawler.
 
> [!NOTE]
> A crawl only follows and maps links found on the specified page and pages linked from it. It does **not** fuzz for unreferenced pages like `dirbuster` or `ffuf`. That can be done with Burp Intruder or Content Discovery, and the results added to the scope if needed.
 
Select **Crawl**, then open the **Scan configuration** tab. **New** builds a custom configuration (crawl speed or limit, whether Burp attempts to log in to forms, etc.). For simplicity, click **Select from library** to choose a preset (or a previously saved custom configuration).
 
Select **Crawl strategy - fastest** and continue to the **Application login** tab. Here we can add credentials for Burp to try on login forms, or record a manual login in the pre-configured browser so Burp knows how to get a session. Scanning as an authenticated user covers parts of the application Burp could not otherwise reach. Since we have no credentials, we leave it empty.
 
Click **OK** to start the crawl. Progress appears in **Dashboard** under **Tasks**.
 
**View details** shows more about the running scan, and the gear icon allows further configuration. When it shows **Crawl Finished**, go back to (`Target>Site map`) to see the updated map.
 
### 13.3 Passive Scanner
 
With the site map built, we can scan the target for vulnerabilities. Choosing **Crawl and Audit** in the **New Scan** dialog runs two scans: a **Passive Vulnerability Scan** and an **Active Vulnerability Scan**.
 
A passive scan does **not send new requests**. It analyzes the source of pages already visited in the target/scope and tries to identify **potential** vulnerabilities, such as missing HTML tags or potential DOM-based XSS. Without sending requests to verify them, it can only suggest potential issues, but Burp assigns a **Confidence** level to each, which helps prioritize them.
 
To run a passive scan only, select the target in (`Target>Site map`) or a request in Proxy History, right-click, and choose **Do passive scan** or **Passively scan this target**. The task appears in **Dashboard**; when it finishes, click **View Details** and open the **Issue activity** tab.
 
All identified issues are also listed in the **Issue activity** pane on the **Dashboard**, with their severity and confidence. We usually look for **High** severity with **Certain** confidence. For very sensitive web applications, include all severity and confidence levels, focusing on **High** severity with **Certain/Firm** confidence.
 
### 13.4 Active Scanner
 
The most powerful part of Burp Scanner is the **Active Vulnerability Scanner**, which runs a more comprehensive scan:
 
1. Runs a crawl and a web fuzzer (like `dirbuster`/`ffuf`) to identify all possible pages
2. Runs a passive scan on all identified pages
3. Checks each vulnerability from the passive scan and sends requests to verify it
4. Performs JavaScript analysis to identify further potential vulnerabilities
5. Fuzzes identified insertion points and parameters for common vulnerabilities like XSS, command injection, SQL injection, and others
 
The Burp active scanner is considered one of the best in its field and is frequently updated by the Burp research team to cover newly identified web vulnerabilities.
 
Start an active scan with **Do active scan** from the right-click menu on a request in Proxy History, or use **New Scan** in **Dashboard** to configure it. This time we select **Crawl and Audit**, which performs everything above.
 
We can set both the crawl and the **Audit** configurations. Audit configurations select which vulnerability types to scan for (default: all), where the scanner inserts its payloads, and more. With **Select from library**, since we are interested in **High** vulnerabilities that may give us control of the back-end server, we choose **Audit checks - critical issues only**. Login details can also be added, as with the crawl.
 
Click **OK** to start; the task appears in the **Tasks** pane on the **Dashboard**.
 
The scan runs all the steps above, so it takes significantly longer than the earlier scans, depending on the configuration. While it runs, we can view its requests via **View details > Logger**, or in Burp's **Logger** tab, which shows all requests that went through or were made by Burp.
 
When the scan is done, open **Issue activity** on the **Dashboard** and filter by **High** and **Certain**.
 
Burp identified an **OS command injection** vulnerability with **High** severity and **Firm** confidence. Clicking it shows the advisory and the request/response, so we can judge whether it is exploitable and how it threatens the web server.
 
### 13.5 Reporting
 
Once all scans are complete, go to (`Target>Site map`), right-click the target, and select (`Issue>Report issues for this host`). Choose the export type and the information to include, then open the exported report in any browser.
 
Burp's report is well organized and can be limited to selected issues by severity/confidence. It includes proof-of-concept details and remediation information. Such reports work as supplementary data for the detailed reports we prepare for clients or developers, or as a reference for later.
 
> [!IMPORTANT]
> Never just export a tool's report and hand it to a client as the final deliverable. Tool reports are useful as **appendix data** for clients who need raw scan data for remediation or to import into a tracking dashboard.
 
---
 
## 14. ZAP Scanner
 
ZAP also includes a web scanner similar to Burp Scanner. **ZAP Scanner** builds site maps with **ZAP Spider** and performs passive and active scans for various types of vulnerabilities.
 
### 14.1 Spider
 
**ZAP Spider** is similar to Burp's Crawler. To start it, locate a request in the **History** tab and select (`Attack>Spider`) from the right-click menu. Alternatively, use the HUD in the pre-configured browser: on the target page, click the second button on the right pane (**Spider Start**), which prompts us to start the scan.
 
> [!NOTE]
> ZAP may say the current website is not in scope and offer to add it automatically before starting; answer **Yes**. The **Scope** is the set of URLs ZAP tests in a generic scan and can be customized to include multiple websites and URLs. Try adding multiple targets to see how the scan behaves.
 
> [!NOTE]
> In some browser versions, ZAP's HUD may not work as intended.
 
After clicking **Start**, the spider crawls the website, finding and validating links, much like Burp's Crawler. Progress is shown on the HUD **Spider** button and in the main ZAP UI, which switches to the **Spider** tab with progress and sent requests. When it finishes, check the **Sites** tab in the main UI, or click the first button on the right pane (**Sites Tree**) for an expandable tree of all identified sites and subdirectories.
 
> [!TIP]
> ZAP also has the **Ajax Spider**, started from the third button on the right pane. Unlike the normal spider, it also identifies links requested through JavaScript AJAX calls, which may run after the page loads. Run it after the normal spider finishes for better coverage; it can find links the normal spider missed, though it takes a bit longer.
 
### 14.2 Passive Scanner
 
While ZAP Spider makes requests, ZAP automatically runs its **passive scanner** on each response, looking for issues in the source code, such as missing security headers or DOM-based XSS. This is why the alerts button may start filling up before we even run the active scanner. Alerts on the left pane are for the current page; the right pane shows overall alerts for the web application, including other pages.
 
The **Alerts** tab in the main UI lists all identified issues. Clicking an alert shows its details and the pages where it was found.
 
### 14.3 Active Scanner
 
Once the site tree is populated, click the **Active Scan** button on the right pane to scan all identified pages. If no spider scan has been run, ZAP runs one automatically to build the site tree. Progress is shown as with the spider.
 
The active scanner tries various attacks against all identified pages and HTTP parameters, which is why it takes longer. As it runs, the alerts button fills with more findings. The main ZAP UI shows more details about the running scan and the requests it sends.
 
When it finishes, review the alerts to decide what to follow up on. All alerts should be reported and considered, but **High** alerts are the ones that usually lead to directly compromising the web application or back-end server. Clicking the **High Alerts** button shows them.
 
Clicking the alert shows more details, including how to replicate and patch it.
 
In the alert details, clicking the URL shows the request and response ZAP used to identify the vulnerability, and we can repeat the request through the ZAP HUD or the ZAP Request Editor.
 
### 14.4 Reporting
 
Finally, generate a report with all findings from ZAP's scans via (`Report>Generate HTML Report`) in the top bar, which prompts for a save location. Reports can also be exported as `XML` or `Markdown`. Open the report in any browser.
 
The report presents all findings in an organized way and is useful as a log for the web applications we scan during a penetration test.
 
---
 
## 15. Web Reconnaissance
 
Web reconnaissance is the foundation of a thorough security assessment. It involves systematically and meticulously collecting information about a target website or web application. Think of it as the preparatory phase before deeper analysis and potential exploitation. It is a critical part of the **Information Gathering** phase of the penetration testing process.
 
The primary goals of web reconnaissance include:
 
| Goal | Description |
| :--- | :--- |
| **Identifying Assets** | Uncovering all publicly accessible components of the target, such as web pages, subdomains, IP addresses, and technologies used. This gives a comprehensive overview of the target's online presence. |
| **Discovering Hidden Information** | Locating sensitive information that may be inadvertently exposed, including backup files, configuration files, or internal documentation. These findings can reveal valuable insights and potential entry points. |
| **Analysing the Attack Surface** | Examining the target's attack surface to identify potential vulnerabilities and weaknesses, assessing technologies, configurations, and possible entry points. |
| **Gathering Intelligence** | Collecting information that can be leveraged for further exploitation or social engineering, such as key personnel, email addresses, or exploitable patterns of behaviour. |
 
Attackers leverage this information to tailor their attacks, targeting specific weaknesses and bypassing security measures. Conversely, defenders use recon to proactively identify and patch vulnerabilities before malicious actors can leverage them.
 
### 15.1 Types of Reconnaissance
 
Web reconnaissance has two fundamental methodologies: **active** and **passive** reconnaissance. Each offers distinct advantages and challenges, and understanding their differences is crucial for adequate information gathering.
 
### 15.2 Active Reconnaissance
 
In active reconnaissance, the attacker **directly interacts** with the target system to gather information:
 
| Technique | Description | Example | Tools | Risk of Detection |
| :--- | :--- | :--- | :--- | :--- |
| `Port Scanning` | Identifying open ports and services running on the target. | Using Nmap to scan a web server for open ports like 80 (HTTP) and 443 (HTTPS). | Nmap, Masscan, Unicornscan | **High**: direct interaction can trigger IDS and firewalls. |
| `Vulnerability Scanning` | Probing the target for known vulnerabilities, such as outdated software or misconfigurations. | Running Nessus against a web application to check for SQL injection or XSS. | Nessus, OpenVAS, Nikto | **High**: scanners send exploit payloads that security solutions can detect. |
| `Network Mapping` | Mapping the target's network topology, including connected devices and their relationships. | Using traceroute to see the path packets take to the target, revealing network hops and infrastructure. | Traceroute, Nmap | **Medium to High**: excessive or unusual traffic can raise suspicion. |
| `Banner Grabbing` | Retrieving information from banners displayed by services on the target. | Connecting to port 80 and examining the HTTP banner to identify the web server software and version. | Netcat, curl | **Low**: minimal interaction, but can still be logged. |
| `OS Fingerprinting` | Identifying the target's operating system. | Using Nmap's OS detection (`-O`) to determine whether the target runs Windows, Linux, or another OS. | Nmap, Xprobe2 | **Low**: usually passive, but some advanced techniques can be detected. |
| `Service Enumeration` | Determining the specific versions of services running on open ports. | Using Nmap's version detection (`-sV`) to tell whether a server runs Apache 2.4.50 or Nginx 1.18.0. | Nmap | **Low**: can be logged but is less likely to trigger alerts. |
| `Web Spidering` | Crawling the target website to identify pages, directories, and files. | Running Burp Suite Spider or OWASP ZAP Spider to map a website's structure and discover hidden resources. | Burp Suite Spider, OWASP ZAP Spider, Scrapy | **Low to Medium**: can be detected if the crawler does not mimic legitimate traffic. |
 
Active reconnaissance gives a direct and often more comprehensive view of the target's infrastructure and security posture, but carries a **higher risk of detection**, as the interactions can trigger alerts or raise suspicion.
 
### 15.3 Passive Reconnaissance
 
Passive reconnaissance gathers information about the target **without directly interacting** with it, relying on publicly available information and resources:
 
| Technique | Description | Example | Tools | Risk of Detection |
| :--- | :--- | :--- | :--- | :--- |
| `Search Engine Queries` | Using search engines to find information about the target, including websites, social media profiles, and news articles. | Searching Google for "`[Target Name] employees`" to find employee information or profiles. | Google, DuckDuckGo, Bing, specialised engines (e.g., Shodan) | **Very Low**: normal internet activity. |
| `WHOIS Lookups` | Querying WHOIS databases for domain registration details. | Running a WHOIS lookup to find the registrant's name, contact information, and name servers. | `whois` CLI, online WHOIS services | **Very Low**: legitimate queries. |
| `DNS` | Analysing DNS records to identify subdomains, mail servers, and other infrastructure. | Using `dig` to enumerate subdomains of a target domain. | dig, nslookup, host, dnsenum, fierce, dnsrecon | **Very Low**: DNS queries are essential to browsing. |
| `Web Archive Analysis` | Examining historical snapshots of the target's website to identify changes, vulnerabilities, or hidden information. | Using the Wayback Machine to view past versions of the target website. | Wayback Machine | **Very Low**: normal activity. |
| `Social Media Analysis` | Gathering information from platforms like LinkedIn, Twitter, or Facebook. | Searching LinkedIn for employees to learn their roles and identify social engineering targets. | LinkedIn, Twitter, Facebook, OSINT tools | **Very Low**: public profiles are not intrusive. |
| `Code Repositories` | Analysing public code repositories for exposed credentials or vulnerabilities. | Searching GitHub for code related to the target that may contain sensitive information. | GitHub, GitLab | **Very Low**: repositories are meant for public access. |
 
Passive reconnaissance is generally **stealthier** and less likely to trigger alarms than active reconnaissance. However, it may yield less comprehensive information, since it relies on what is already publicly accessible.
 
The next sections cover the essential tools and techniques of web reconnaissance, starting with **WHOIS**. Understanding WHOIS gives access to vital information about domain registration, ownership, and the target's digital infrastructure, laying the groundwork for the more advanced recon methods that follow.
 
---
 
## 16. WHOIS
 
WHOIS is a widely used query and response protocol designed to access databases that store information about registered internet resources. Primarily associated with domain names, WHOIS can also provide details about IP address blocks and autonomous systems. Think of it as a giant phonebook for the internet, letting you look up who owns or is responsible for various online assets.
 
```shell
lolbindbg@htb[/htb]$ whois inlanefreight.com
 
[...]
Domain Name: inlanefreight.com
Registry Domain ID: 2420436757_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.registrar.amazon
Registrar URL: https://registrar.amazon.com
Updated Date: 2023-07-03T01:11:15Z
Creation Date: 2019-08-05T22:43:09Z
```
 
Each WHOIS record typically contains:
 
| Field | Description |
| :--- | :--- |
| **Domain Name** | The domain name itself (e.g., `example.com`). |
| **Registrar** | The company where the domain was registered (e.g., GoDaddy, Namecheap). |
| **Registrant Contact** | The person or organization that registered the domain. |
| **Administrative Contact** | The person responsible for managing the domain. |
| **Technical Contact** | The person handling technical issues related to the domain. |
| **Creation and Expiration Dates** | When the domain was registered and when it is set to expire. |
| **Name Servers** | Servers that translate the domain name into an IP address. |
 
### 16.1 History of WHOIS
 
The history of WHOIS is intrinsically linked to the vision and dedication of **Elizabeth Feinler**, a computer scientist who played a pivotal role in shaping the early internet.
 
In the 1970s, Feinler and her team at the **Stanford Research Institute's Network Information Center (NIC)** recognised the need for a system to track and manage the growing number of network resources on the **ARPANET**, the precursor to the modern internet. Their solution was the **WHOIS directory**, a rudimentary yet groundbreaking database that stored information about network users, hostnames, and domain names.
 
### 16.2 Why WHOIS Matters for Web Recon
 
WHOIS data is a treasure trove of information for penetration testers during reconnaissance. It offers valuable insights into the target organization's digital footprint and potential vulnerabilities:
 
- **Identifying Key Personnel**: WHOIS records often reveal the names, email addresses, and phone numbers of individuals responsible for managing the domain. This can be leveraged for social engineering or to identify targets for phishing campaigns.
- **Discovering Network Infrastructure**: Technical details like name servers and IP addresses provide clues about the target's network infrastructure, helping identify potential entry points or misconfigurations.
- **Historical Data Analysis**: Historical WHOIS records, available through services like [WhoisFreaks](https://whoisfreaks.com/), can reveal changes in ownership, contact information, or technical details over time, useful for tracking the evolution of the target's digital presence.
 
### 16.3 Scenarios
 
The following scenarios illustrate the value of WHOIS data.
 
#### Scenario 1: Phishing Investigation
 
An email security gateway flags a suspicious email sent to multiple employees. It claims to be from the company's bank and urges recipients to click a link to update their account information. A security analyst investigates, starting with a WHOIS lookup on the domain linked in the email.
 
The WHOIS record reveals:
 
- **Registration Date:** the domain was registered just a few days ago.
- **Registrant:** the registrant's information is hidden behind a privacy service.
- **Name Servers:** associated with a known **bulletproof hosting** provider often used for malicious activities.
 
This combination raises significant red flags. The recent registration, hidden registrant information, and suspicious hosting strongly suggest a phishing campaign. The analyst promptly alerts the company's IT department to block the domain and warns employees about the scam.
 
Further investigation into the hosting provider and associated IP addresses may uncover additional phishing domains or infrastructure used by the threat actor.
 
