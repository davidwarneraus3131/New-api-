task 1

function firstNonRepeatingChar($str) {

    $count = [];

    // Count characters
    for($i = 0; $i < strlen($str); $i++) {

        $char = $str[$i];

        if(isset($count[$char])) {
            $count[$char]++;
        } else {
            $count[$char] = 1;
        }

    }

    // Find first non-repeating
    for($i = 0; $i < strlen($str); $i++) {

        if($count[$str[$i]] == 1){
            return $str[$i];
        }

    }

    return "No unique character";

}




task 2


<?php
/*
Plugin Name: API Posts Task
Description: Fetch API and create custom post type
Version: 1.0
Author: Sridhar
*/


function create_api_posts_cpt() {

register_post_type('api_posts',[
'label'=>'API Posts',
'public'=>true,
'supports'=>['title','editor']
]);

}

add_action(
'init',
'create_api_posts_cpt'
);





function fetch_api_posts_data(){

$response=wp_remote_get(
'https://jsonplaceholder.typicode.com/posts/'
);

if(is_wp_error($response)){
return;
}

$posts=json_decode(
wp_remote_retrieve_body($response)
);

foreach($posts as $post){

if(!post_exists($post->title)){

$post_id=wp_insert_post([

'post_title'=>$post->title,

'post_content'=>$post->body,

'post_status'=>'publish',

'post_type'=>'api_posts'

]);

update_post_meta(
$post_id,
'user_id',
$post->userId
);

update_post_meta(
$post_id,
'api_id',
$post->id
);

}

}

}

add_action(
'init',
'fetch_api_posts_data'
);

Shortcode

function display_api_posts_table(){

$args=[
'post_type'=>'api_posts',
'posts_per_page'=>-1
];

$query=new WP_Query($args);

$output='
<table border="1">
<tr>
<th>ID</th>
<th>UserID</th>
<th>Title</th>
<th>Body</th>
</tr>';

while($query->have_posts()){

$query->the_post();

$output.='
<tr>

<td>'.get_post_meta(
get_the_ID(),
'api_id',
true
).'</td>

<td>'.get_post_meta(
get_the_ID(),
'user_id',
true
).'</td>

<td>'.get_the_title().'</td>

<td>'.get_the_content().'</td>

</tr>';

}

$output.='</table>';

wp_reset_postdata();

return $output;

}

add_shortcode(
'api_posts_table',
'display_api_posts_table'
);

Short code ::[api_posts_table]





