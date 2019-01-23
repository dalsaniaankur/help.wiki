# Awesome WordPress
## Custom Post / register_post_type
(https://codex.wordpress.org/Function_Reference/register_post_type)

`function movie_custom_post_type()
{

    // Set UI labels for Custom Post Type
    $labels = ['name'               => _x( 'Movies', 'Post Type General Name', 'twentythirteen' ),
               'singular_name'      => _x( 'Movie', 'Post Type Singular Name', 'twentythirteen' ),
               'add_new'            => __( 'Add New', 'twentythirteen' ),
               'add_new_item'       => __( 'Add New Movie', 'twentythirteen' ),
               'edit_item'          => __( 'Edit Movie', 'twentythirteen' ),
               'new_item'           => __( 'Add Movie', 'twentythirteen' ),
               'view_item'          => __( 'View Movie', 'twentythirteen' ),
               'view_items'         => __( 'View Movies', 'twentythirteen' ),
               'search_items'       => __( 'Search Movie', 'twentythirteen' ),
               'not_found'          => __( 'No movies found', 'twentythirteen' ),
               'not_found_in_trash' => __( 'No movies found in Trash', 'twentythirteen' ),
               'parent_item_colon'  => __( 'Parent Movie', 'twentythirteen' ),
               'all_items'          => __( 'All Movies', 'twentythirteen' ),
               'menu_name'          => __( 'Movies', 'twentythirteen' ),
               'update_item'        => __( 'Update Movie', 'twentythirteen' ),];

    $args = ['label'               => __( 'movies', 'twentythirteen' ),
             'description'         => __( 'Movie news and reviews', 'twentythirteen' ),
             'labels'              => $labels,
             'supports'            => ['title',
                                       'editor',
                                       'excerpt',
                                       'author',
                                       'thumbnail',
                                       'comments',
                                       'revisions',
                                       'custom-fields',],
             'taxonomies'          => ['categories'],
             'hierarchical'        => false,
             'public'              => true,
             'show_ui'             => true,
             'show_in_menu'        => true,
             'show_in_nav_menus'   => true,
             'show_in_admin_bar'   => true,
             'menu_position'       => 4,
             'can_export'          => true,
             'has_archive'         => true,
             'exclude_from_search' => false,
             'publicly_queryable'  => true,
             'capability_type'     => 'page',
             /*'capability_type'     =>  array('movie', 'movies'),
             'capability_type' => 'movie',
             'capabilities' => array(
                 'publish_posts' => 'publish_movies',
                 'edit_posts' => 'edit_movies',
                 'edit_others_posts' => 'edit_others_movies',
                 'delete_posts' => 'delete_movies',
                 'delete_others_posts' => 'delete_others_movies',
                 'read_private_posts' => 'read_private_movies',
                 'edit_post' => 'edit_movie',
                 'delete_post' => 'delete_movie',
                 'read_post' => 'read_movie',
             ),*/];

    register_post_type( 'movies', $args );
}

add_action( 'init', 'movie_custom_post_type', 0 );`


