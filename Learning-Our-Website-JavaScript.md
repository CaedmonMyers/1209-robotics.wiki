# Learning Our Website: JavaScript

## Animate Link Hover
We use a very small amount of JavaScript on our website. At the moment, it is only used for link animations for inline text and loading files like the header and footer. The code below is used to animate the change from white to orange and back again when hovering on the text. This works with the HTML and CSS styles to get the links to change color because CSS doesn't let us animate this.

```js

document.addEventListener('DOMContentLoaded', () => {
    const links = document.querySelectorAll('.inlineLink');

    links.forEach(link => {
        const text = link.textContent;
        link.innerHTML = '';

        Array.from(text).forEach((char, i) => {
            const span = document.createElement('span');
            span.textContent = char;
            span.style.color = 'white';
            link.appendChild(span);
        });

        link.addEventListener('mouseover', () => {
            Array.from(link.children).forEach((span, i) => {
                setTimeout(() => {
                    span.style.color = '#FF7438';
                }, i * 7);
            });
        });

        link.addEventListener('mouseout', () => {
            Array.from(link.children).forEach((span, i) => {
                setTimeout(() => {
                    span.style.color = 'white';
                }, i * 7);
            });
        });
    });
});
```

## Embedding Files with JS
We also use JavaScript to load the header, footer, and socials links on each page. The code for that is below:
```js
$(function () {
    $("#header").load("header.html");
    $("#footer").load("footer.html");
    $("#socials").load("socials.html");
});
```
This code is embedded in an HTML ```<script>``` tag on pages where it's needed.

Do not under any circumstances add script.js in any files being embedded using the above method. This includes header.html, footer.html, and socials.html. This will slow down the website on every page and will cause a bunch of bugs (I know this from spending several hours of debugging this exact problem). It will basically cause an infinite loop of loading these files and crash the website eventually.