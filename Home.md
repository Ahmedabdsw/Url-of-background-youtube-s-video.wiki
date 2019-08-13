Welcome to wiki of the ### Url-of-background-youtube-s-video!
### code verion 1
`<?php
// code verion 1
$url='https://www.youtube.com/embed/IMJHc6CLbPM?width%3D640%26amp%3';
	$gurl=parse_url( $url);
	$pic=explode('/',$gurl['path']);
	$id=$pic[2];
$item_img='https://i1.ytimg.com/vi/'.$id.'/hqdefault.jpg';
// show in html code
echo '<img src="'.$item_img.'">';
?>`

### code verion 2
`<?php
// code verion 2
$url='https://www.youtube.com/watch?v=v80leBOVqTM';
    parse_str( parse_url( $url, PHP_URL_QUERY ), $my_array_of_vars );
    $id=$my_array_of_vars['v'];
$item_img='https://i1.ytimg.com/vi/'.$id.'/hqdefault.jpg';
// show in html code
echo '<img src="'.$item_img.'">';

?>`