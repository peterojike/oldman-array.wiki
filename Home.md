Welcome to the oldman-array wiki!

<html>
<head>
<link type="text/css"
	  rel="stylesheet"
	  href="story.css" />
<title> Old Man Poem with Arrays and Loop</title>
</head>
<body>
<?php
$place = array(
	"", //Counting begins at the number zero
	"on my thumb",
	"on my shoe",
	"on my knee" ,
	"on a door");

//print out song
for($verse=1; $verse<=4; $verse++){
		
		print <<<HERE
		<p>
	This old man, He played $verse <br />
	He played knick-knack $place[$verse] <br />
	...with a knick, knack, paddy-whack <br />
	give a dog a bone <br/>
	This old man came rolling home
		</p>
HERE;
	} //End loop
	
	?>
</body>
</html>