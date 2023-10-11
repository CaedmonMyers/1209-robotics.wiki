# Learning our Website: HTML
This page will help you learn how to edit the HTML on our website and help you get familiar with what the code does.

## Basic Stricture Template
[This page](https://github.com/CaedmonMyers/untitled-repo/blob/main/template.html) demonstrates the basic elements on our website and is the page we will be using to explain code mostly.

<details>
    <summary>Full Template Code</summary>

```HTML
<!DOCTYPE html>

<head>
    <!--This code requests for search engines to avoid indexing the site-->
    <meta name="robots" content="noindex">

    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!--Import Jquery to load header and footer-->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <!--Link CSS-->
    <link rel="stylesheet" type="text/css" media="all" href="css/base.css" />
    <!--Link Javascript for link hover animations and other similar features-->
    <script src="js/script.js"></script>
    <!--Page title in tabs and search results-->
    <title>Page Name | 12:09 Robohornets</title>
    <!--Description for search results. The content of this is extremely important to optimizing our SEO.-->
    <meta name="description"
        content="Description for Google Search results">

    <!--Favicon Code-->
    <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
    <link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
    <link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
    <link rel="manifest" href="/site.webmanifest">
    <link rel="mask-icon" href="/safari-pinned-tab.svg" color="#ef893d">
    <meta name="msapplication-TileColor" content="#da532c">
    <meta name="theme-color" content="#ffffff">

    <!--Code for Microsoft Clarity heatmap and analytics-->
    <script type="text/javascript">
        (function(c,l,a,r,i,t,y){
            c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
            t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
            y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
        })(window, document, "clarity", "script", "j6oi0l76n9");
    </script>

<!--Code for Google Analytics-->
    <!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-B1QD5KKPDC"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-B1QD5KKPDC');
</script>
</head>

<body style="background-color: #484848">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!--Code to display header-->
    <div id="header" class="headerContainer"></div>

    <!--Banner image and page title-->
    <div class="ZStack">
        <img src="Images/Banners/coverImage.png" class="titleImage">
        <h1 class="titleText">Header Title</h1>
        <br>


        <div class="lowerContent">
            <div class="bodyContainer">
                <h3 class="bodyText">Description Text</h3>
            </div>

            <br>

            <div class="bodyContainer">
                <h2 class="leftAlign">Example Title</h2>
                <h3 class="bodyText">Description Text</h3>
            </div>

            <br>

            <div class="bodyContainer">
                <h2 class="leftAlign">Button Section Title</h2>
                <div class="buttonContainer">
                    <a href="" class="defaultButton">Learn More</a>
                </div>
            </div>

            <div id="socials" class="socialsContainer"></div>

            <br>
            <br>

            <!--Display footer-->
            <div id="footer" class="footerContainer"></div>
        </div>
        <!--This script loads in the header and footer files so they can be used-->
        <script>
            $(function () {
                $("#header").load("header.html");
                $("#footer").load("footer.html");
                $("#socials").load("socials.html");
            });
        </script>
</body>
</div>
```
</details>


## HTML head section
### Link CSS
- This code links the CSS for the whole website to the html page
```HTML
<link rel="stylesheet" type="text/css" media="all" href="css/base.css" />
```

### Connect JavaScript
- This code connects the JavaScript file for the website. It contains code to load headers and footers as well as for link hover animations.
```js
<script src="js/script.js"></script>
```

### Add Jquery
- Jquery is a library we use to load external html files including the website header and footer.
- It has to be imported on any pages that need these elements.
- The following code can be used to add this:
```HTML
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
```

### Viewport
- TBH, I kind of forgot what this does but I think it helps with mobile compatibility
```HTML
<meta name="viewport" content="width=device-width, initial-scale=1">
```

### Title
- This element is the code for the title that shows in browser tabs and in search results.
- The title should be formatted as the page name separated by a ```|``` and then the site name.
- It will look something like this: 
```HTML
<title>Page Name | 12:09 Robohornets</title>
```

### Description
- This element adds a description for search results
- It is important for SEO
```HTML
<meta name="description" content="Description for Google Search results">
```

### Markdown Formatting
- On pages that use markdown, the following two pieces of code are required
- Imports markdown formatting library:
```HTML
<script type="module" src="https://md-block.verou.me/md-block.js"></script>
```
- Loads default markdown CSS styles
```HTML
<link rel="stylesheet" href="css/markdown.css">
```

### Favicons
- These elements link images from the site root directory to the images that show up next to the tab title or when pinned
- This requires multiple lines of code to account for different devices
- You can use online websites like this one to generate code and favicon files
- Here's the code for the current website setup:
```HTML
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
<link rel="manifest" href="/site.webmanifest">
<link rel="mask-icon" href="/safari-pinned-tab.svg" color="#ef893d">
<meta name="msapplication-TileColor" content="#da532c">
<meta name="theme-color" content="#ffffff">
```

### Google Analytics
- Google Analytics is used to monitor numbers of users, live viewers, and basic user demographics
- The following code is used for Google Analytics
```HTML
<script async src="https://www.googletagmanager.com/gtag/js?id=G-B1QD5KKPDC"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-B1QD5KKPDC');
</script>
```

### Microsoft Clarity
- Microsoft Clarity is used for site heatmaps and user site recordings
- The following code is used for Microsoft Clarity
```HTML
<script type="text/javascript">
    (function(c,l,a,r,i,t,y){
        c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
        t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
        y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
    })(window, document, "clarity", "script", "j6oi0l76n9");
</script>
```

### Noindex
- You might see this code on some pages. This discourages search engines from indexing them meaning they won't be in search results.
- It doesn't 100% prevent the search engine from indexing them, but they probably won't.
- Here's the code for that:
```HTML
<meta name="robots" content="noindex">
```

## HTML body section

### Header
- This displays the header file from header.html in the root directory
```HTML
<div id="header" class="headerContainer"></div>
```

### ZStack
- Below the header, the rest of the code is embedded in a div with the class "ZStack"
- This ensures everything on the page is layered correctly (some pages are fine without it)
```HTML
<div class="ZStack">
```

### Page Cover
- This code is an image with centered text to display the page name at the top of the page
- titleText can be edited to change the text for this element
```HTML
<img src="Images/Banners/coverImage.png" class="titleImage">
<h1 class="titleText">Header Title</h1>
```

### lowerContent Class
- The code below the page cover has to be included in a div with the class "lowerContent"
- If this code is not added, everything will be layered on top of the page cover
```HTML
<div class="lowerContent">
```

### Pages using Markdown
- On any pages that show a markdown file, add this code after the page cover
- This positions the markdown file below the cover on all devices
```HTML
<div class="bodyContainer">
    <h3 class="transparentAligner"> - </h3>
</div>
```

### Content Containers
These are different types of containers for body content.

#### Body Text
- This code is for a container with just body text
```HTML
<div class="bodyContainer">
     <h3 class="bodyText">Description Text</h3>
</div>
```

#### Header with Body
- This code is for a container with a header and body text
```HTML
<div class="bodyContainer">
    <h2 class="leftAlign">Example Title</h2>
    <h3 class="bodyText">Description Text</h3>
</div>
```

#### Header with Button
- This code is for a container with a header and a button
```HTML
<div class="bodyContainer">
    <h2 class="leftAlign">Button Section Title</h2>
    <div class="buttonContainer">
        <a href="" class="defaultButton">Learn More</a>
        <!--Add more buttons here-->
    </div>
</div>
```

#### Mixing Styles
- The elements from the above types can be mixed in any order if you need a different layout or number of items


### Socials
- The following code displays the social media icons from the socials.html file
```HTML
<div id="socials" class="socialsContainer"></div>
```

### Markdown Files
- This code shows markdown from a website file
```HTML
<div class="markdownBlock">
    <md-block src="example.md"></md-block>
</div>
```

### Footer
- This code displays the footer from the footer.html file
```HTML
<div id="footer" class="footerContainer"></div>
```

### Loading files from Jquery
- This code is no longer required in the HTML. As long as you connect JavaScript, these will load correctly without more code.
- If you don't need the animated links, you can add this to the page instead. The adding ```script.js``` method mentioned above works better and I would still recommend that one.
```HTML
<script>
    $(function () {
        $("#header").load("header.html");
        $("#footer").load("footer.html");
        $("#socials").load("socials.html");
    });
</script>
```