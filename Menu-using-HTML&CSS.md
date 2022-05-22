# Menu using HTML&CSS
HTML
---
We're going to explain the basic structure of the menu build by Awa in [Code with AKA](https://codewithawa.com/posts/how-to-create-a-blog-in-php-and-mysql-database) using the same code he used in his post:

1. Create a div that contain the menu, that was work like a _container box_

``` HTML
<div class="navbar">
</div>
```

2. Inside de div (_container box_) we had created in the last step we add two more _boxes_, the first one contains the logo information related with the logo of our page. The second one is created to contain the menu of the page in our case contains 4 options with the respective reference to another pages

``` HTML
<div class="navbar">
   <div class="logo">
   </div>
   <ul>
      <li><a class="active" href="index.php">Home</a></li>
      <li><a href="#news">News</a></li>
      <li><a href="#contact">Contact</a></li>
      <li><a href="#about">About</a></li>
   <ul>
</div>
```

3. Related to the HTML code the last step is add the information inside the #logo_div# _box_ in this case we're going to add a reference to the same page and a header with the name of the page

``` HTML
<div class="navbar">
   <div class="logo">
      <a href="index.php">
         <h1>LifeBlog</h1>
      </a>
   </div>
   <ul>
      <li><a class="active" href="index.php">Home</a></li>
      <li><a href="#news">News</a></li>
      <li><a href="#contact">Contact</a></li>
      <li><a href="#about">About</a></li>
   <ul>
</div>
```

## Result
![HTML](https://live.staticflickr.com/65535/52090252570_e0a0cc34a7.jpg)

CSS
---
1. The first block of element we are going to add some style is the _container box_ with the class name 'navbar'
``` CSS
.navbar{
   margin: 0 auto;
   overflow: hidden;
   background-color: #3E606F;
   border-radius: 0px 0px 6px 6px;
}
```

   * Explained the code below the [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) property is used to bring a margin between the parent box and the _container box_ of 0px between the top and bottom of the _box_ and an auto margin between the right and left of the _box_.

   * The [overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow) property indicated that the content inside the _box_ will be hidden if the content is out of the limit of the _box_.

   * The [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) set the navigation menu with the color corresponding to #3E606F

   * And the [border-radius](https://www.w3schools.com/CSSref/css3_pr_border-radius.asp) defines the border radius of the cornet of the _box_ element.

2. Another important element is the _unordered list_ ([ul](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul)) and the related elements ([li](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/li))

``` CSS
.navbar ul {
    list-style-type: none;
    float: right;
}
.navbar ul li {
    float: left;
    font-family: 'Noto Serif', serif;
}
```

   * The [list-style-type](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style-type) is use for set the bullet point in an unordered list, in our case is set with not value (none).

   * The [float](https://developer.mozilla.org/en-US/docs/Web/CSS/float) property places an element on the left or right side of its container, in our case we set the unordered list to the right of the _navbar_ container. Also we set the li tag with the float property to left to put in line each one in the unordered list.

   * The [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)propety set the family letter of the text inside of the li tag html.

3.  The html tag [anchor element (\<a\>\</a\>)](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a) with [its href attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#attr-href), creates a hyperlink to web pages, files, email addresses, locations in the same page, or anything else a URL can address.

``` CSS
.navbar ul li a {
    display: block;
    color: white;
    text-align: center;
    padding: 20px 28px;
    text-decoration: none;
}
.navbar ul li a:hover {
	color: #B9E6F2;
    background-color: #334F5C;
}
```

4.
``` CSS
.navbar .logo_div {
	float: left; 
	padding-top: 5px;
	padding-left: 40px;
}
.navbar .logo_div h1 {
	color: #B9E6F2;
	font-size: 3em;
	letter-spacing: 5px;
	font-weight: 100;
	font-family: 'Tangerine', cursive;
}
```

A full example of the menu explained in this wiki can be found [here](https://codepen.io/estebansegura17031992/pen/bGLrVXm) 
   