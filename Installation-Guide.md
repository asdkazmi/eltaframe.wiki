
To start work with ELTA, first we need to install ELTA in our webpage.

Download ELTA sources from github repositary <a href="https://github.com/asdkazmi/eltaframe/tree/master/eltaframe" target="_blank">ELTA GitHub Repositary</a>

ELTA include following sources.

First of all we need to add JQuery library at the top of following sources.

* CSS file (required)

  `<link rel="stylesheet" href="https://asdkazmi.github.io/eltaframe/main.css">`

* JS file (required)

  `<script type="text/javascript" src="https://asdkazmi.github.io/eltaframe/main.js"></script>`

* Canvas JS file (optional) only if want to use ELTA canvas icons.

  `<script type="text/javascript" src="https://asdkazmi.github.io/eltaframe/canvas-icons.js"></script>`

Note: Project is under development, so we are not going to provide minified JS and CSS sources.

After download these files, we need to start template.

````
<!DOCTYPE html>
<html>
<head>
	<title>Your webpage Title</title>
	<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no"> <!-- Necessary for responsive webpage -->

	<!-- eltaframe sources -->
	<script type="text/javascript" src="eltaframe/jquery.min.js"></script>
	<script type="text/javascript" src="eltaframe/main.js"></script>
	<link rel="stylesheet" type="text/css" href="eltaframe/main.css" />
</head>
<body>
<!-- Web Page content goes here -->
</body>
</html>
````

In above exampel we have one *meta* tag which necessary for mobile view responsive design. Here is another *script* file which is JQuery library and necessary to add before ELTA *script* source to run ELTA JavaScript file because of based on JQuery.

After finishing this, next we are going to use ELTA.