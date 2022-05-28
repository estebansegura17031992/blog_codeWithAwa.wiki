# Beautiful Banner with HTML&CSS

## HTML
1. Create a div block that work has the container
```HTML
<div class="banner">
</div>
```

2. Add 2 divs blocks inside the _container block_, first to the text and the second will be using to show a simple form
```HTML
<div class="banner">
    <div class="welcome_msg">
    </div>
    <div class="login_div">
    </div>
</div>
```

3. Inside the first div (_welcone_msg_) that we build before we will going to add a header (\<h1>) tag, a paragraph (\<p>) tag and an anchor tag with a the respective reference to call another page (Don't worry about the register.php, we will talk about that in the future). 
```HTML
<div class="banner">
    <div class="welcome_msg">
        <h1>Today's Inspiration</h1>
		<p> 
		    One day your life <br> 
		    will flash before your eyes. <br> 
		    Make sure it's worth watching. <br>
			<span>~ Gerard Way</span>
		</p>
		<a href="register.php" class="btn">Join us!</a>
    </div>
    <div class="login_div">
    </div>
</div>
```

4. Inside the second div (_login_div_) we going to add a [form](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) to process the information inside the [input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) tags when we click the [button](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) tag
```HTML
<div class="banner">
    <div class="welcome_msg">
        <h1>Today's Inspiration</h1>
		<p> 
		    One day your life <br> 
		    will flash before your eyes. <br> 
		    Make sure it's worth watching. <br>
			<span>~ Gerard Way</span>
		</p>
		<a href="register.php" class="btn">Join us!</a>
    </div>
    <div class="login_div">
        <form action="index.php" method="post" >
			<h2>Login</h2>
			<input type="text" name="username" placeholder="Username">
			<input type="password" name="password"  placeholder="Password"> 
			<button class="btn" type="submit" name="login_btn">Sign in</button>
		</form>
    </div>
</div>
```

## HTML Result
![HTML](https://live.staticflickr.com/65535/52097760125_c2d1e5b31a.jpg)

## CSS
The first element that was be stilyng going to be the _container_box_ with class name _banner_, first adding a 5 pixeles on top and bottom related to his parent (in this case the parent is the window) and a *[auto](https://developer.mozilla.org/en-US/docs/learn/css/building_blocks#auto_margins)* (they take up the available horizontal space in the element’s container equally ) property on left and right sides related to his parents. Also set the minimum height([min-height](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height)) of the content in 400 pixeles, prevents that the height of the content becoming smaller thant the value specified. The letters inside the elements going to set white, and the border-radius of the container going to set in 5 pixeles, also set and image and give a size inside the containers using the properties [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) and [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size). 

``` CSS
.banner {
	margin: 5px auto;
	min-height: 400px;
	color: white;
	border-radius: 5px;
	background-image: url('../images/banner.jpg');
	background-size: 100% 100%;
}
```


We going to set the elements with the _btn_ class name with the letter color to white, give them a background color (#4E6166) to the element, align the content to the center, set the border property to none, give them a border radius of 5 pixeles, [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) the element like a block, give a letter spacing of 0.1 em, a margin of 10 pixeles on top and bottom, a padding of 13 pixeles on top and bottom and a 20 pixeles on left and right and remove the text decoration of the element.
``` CSS
.btn {
	color: white;
	background: #4E6166;
	text-align: center;
	border: none;
	border-radius: 5px;
	display: block;
	letter-spacing: .1em;
	margin: 10px 0px;
	padding: 13px 20px;
	text-decoration: none;
}
```
### Message CSS
1. The first div inside the container div going to styles with a with property of 45% related the container, float to the left related to his container and the other elements and give a padding of 20 pixeles.
``` CSS
.banner .welcome_msg {
	width: 45%;
	float: left;
	padding: 20px;
}
```
2. The header (\<h1>) tag inside the first div going to styles with a color different to was set in the conteiner, a margin of 25 pixeles on top and bottom, a font size of 2.4em to given a size to the letters and define a font familiy with the value 'Averia Serif Libre'

``` CSS
.banner .welcome_msg h1 {
	color: #B9E6F2;
	margin: 25px 0px;
	font-size: 2.4em;
	font-family: 'Averia Serif Libre', cursive;
}
```
3. The paragraph (\<p>) tag inside the first div going to styles with a white color, a size of the letter ([font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size)) property to set the height of a line box. It's commonly used to set the distance between lines of text. of 1.5em and a ([line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height)) and font familiy with the value 'Noto Serif'.
``` CSS
.banner .welcome_msg p {
	color: white; 
	font-size: 1.5em;
	line-height: 1.8em;
    font-family: 'Noto Serif', serif;
}
```
4. We going to give a size 0.81 em and give a color (#3E606F) to the letters inside [span](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/span) element.
``` CSS
.banner .welcome_msg p span {
	font-size: .81em; 
	color: #3E606F;
}
```
5. The anchor element with the text 'Join Us! going to styled with a width of 30%, a margin of 20 pixeles on top and bottom, a padding of 12 pixeles on top and bottom and 15 pixeles on left and right, a 1.2 em of letter size and without text decoretarion
``` CSS
.banner .welcome_msg a {
	width: 30%;
	margin: 20px 0px;
	padding: 12px 15px;
	font-size: 1.2em;
	text-decoration: none;
}
```

6. An important characteristic of the CSS lenguage is the [pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes). A pseudo-class is a keyword added to a selector that specifies a special state of the selected element(s). One of this pseudo-class is [hover](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover) that activate when the users interact with an element but not necessarily activate it. In our case when the user interact with the anchor element inside the _welcome_msg_ div change the color of the background.
``` CSS
.banner .welcome_msg a:hover {
	background: #374447;
}
```
#### Partial Result
![Partial Result](https://live.staticflickr.com/65535/52104052181_7cc4d21eda.jpg)

### Login Form CSS
1. Now we going to work in the second div _login_dev_, give them a 50% of with related to his parent and float to the left of this container.
``` CSS
.banner .login_div {
	width: 50%;
	float: left;
}
```
2. The [form](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) element is used to submmit the information using PHP or another server language, we are going to set the margin property of 40 pixeles on the top of the form element that contains the inputs elements
``` CSS
.banner .login_div form {
	margin-top: 40px;
}
```

3. Inside the form element, we are going to set the header with a color letter equal to white, a margin of 20 pixeles in the bottom and a and font familiy with the value 'Noto Serif'.
``` CSS
.banner .login_div form h2 {
	color: white;
	margin-bottom: 20px;
    font-family: 'Noto Serif', serif;
}
```

4. As we mentioned before, the [input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) element is used to get information for the user, in this example we are going to set a width of 60%, a color letter equal to white, a border with the next properties: a 1 pixel of border size, a solid styled and border with a white color, a margin on top and bottom equal to 10 pixeles and on left and right on auto, a letter spacing on 1,3 pixeles and afont family with the value of 'Noto-Serif'.
``` CSS
.banner .login_div form input {
	width: 60%;
	color: white;
	border: 1px solid white;
	margin: 10px auto;
	letter-spacing: 1.3px;
    font-family: 'Noto Serif', serif;
}
```

5. The button element inside on the _login_div_ will be display in 'block', with a background color set in #006384 hex color and with a margin left set in 20 percentage.
``` CSS
.banner .login_div form button {
	display: block;
	background: #006384;
	margin-left: 20%;
}
```

## CSS Result
![CSS](https://live.staticflickr.com/65535/52104558515_7d6111921b.jpg)

A full example of the menu explained in this wiki can be found [here](https://codepen.io/estebansegura17031992/pen/ExQwBKe) 