# Config

## register

### `post_templates`

Post Templates, support custom post type.

- hook: [theme_page_templates](https://developer.wordpress.org/reference/hooks/theme_page_templates/)
- key: `Model` model class name
- value: `string|array`

```php
'post_templates' => array(
    'Home' => 'Home Page',
    'Example' => array('Example Template', 'page, post') // since WP 4.7
),
```

[Read more](https://make.wordpress.org/core/2016/11/03/post-type-templates-in-4-7/)

### `nav_menus`

Registers navigation menu locations.

- function: [register_nav_menus](https://developer.wordpress.org/reference/functions/register_nav_menus/)
- key: `string` menu location identifiers (like a slug)
- value: `string` Descriptive text

```php
'nav_menus' => array(
    'header' => 'Header Navigation',
    'footer' => 'Footer Navigation'
),
```

### `post_types`

Registers post types

- function: [register_nav_menus](https://developer.wordpress.org/reference/functions/register_nav_menus/)

**Parameters**

- model: `Model`

```php
'post_types' => array(
    'example' => array(
        'model' => 'Post', // default: Post
        'labels' => array(
            'name' => 'Examples',
            'singular_name' => 'Example',
        ),
        // 'taxonomies' => array('post_tag'),
        // 'show_in_rest' => true,
        // 'rest_base' => 'example',
        'public' => true,
        'menu_position' => 20,
        'has_archive' => true,
        'rewrite' => array('slug' => 'example'),
        'supports' => array( 'title', 'editor', 'thumbnail' ),
    ),
),
```

### `taxonomies`

Creates or modifies taxonomies object.

- function: [register_taxonomy](https://developer.wordpress.org/reference/functions/register_nav_menus/)

**Parameters**

- model: `Model`

```php
'taxonomies' => array(

    'example_tax' => array(
        'model' => 'Term', // Model class name, defualt `Term`
        'hierarchical' => true,
        'object_type' => 'example',
        'public' => true,
        'rewrite' => array('slug' => 'example-tax'),
        'labels' => array(
            'name' => 'Example Taxes',
            'singular_name' => 'Example Tax',
        ),
    ),

),
```

### `admin_menus`

Registers admin menus

- function: 
  - [add_menu_page](https://developer.wordpress.org/reference/functions/add_menu_page/)
  - [add_submenu_page](https://developer.wordpress.org/reference/functions/add_submenu_page/)

**Parameters**

- view `View` View class name
- link `string` 

```php
'admin_menus' => array(
    'custom-menu' => array(
        'page_title' => 'Custom Menu',
        'menu_title' => 'Custom Menu',
        'capability' => 'edit_posts',
        // 'menu_slug' => 'custom-menu',
        'view' => 'Admin\CustomMenu', // 对应的 View Class
        'icon_url' => '',
        'position' => 6,
        'sub_menu' => array(
            'custom-submenu' => array(
                // 'parent_slug' => '',
                'page_title' => 'Custom Submenu',
                'menu_title' => 'Custom Submenu',
                'capability' => 'edit_posts',
                // 'menu_slug' => '',
                'view' => 'Admin\CustomSubmenu',
            ),
            'custom-link' => array(
                // 'parent_slug' => '',
                'menu_title' => 'Post',
                'capability' => 'edit_posts',
                'link' => 'edit.php?post_type=post',
            ),
        ),
    ),
),
```

### `options_page`

Registers ACF options pages

- function: 
  - [acf_add_options_page](https://www.advancedcustomfields.com/resources/acf_add_options_page/)
  - [acf_add_options_sub_page](https://www.advancedcustomfields.com/resources/acf_add_options_sub_page/)

```php
'options_pages' => array(
    'theme-settings' => array(
        'page_title'    => 'Theme General Settings',
        'menu_title'    => 'Theme Settings',
        // 'menu_slug'  => 'theme-settings',
        'capability'    => 'edit_posts',
        'redirect'  => false
        'sub_menu' => array(
            'social-settings' => array(
                'page_title'    => 'Social Settings',
                'menu_title'    => 'Social',
            )
        )
    ),
),
```

### `aliases`

Creates an alias for a class

- function: [class_alias](http://php.net/manual/en/function.class-alias.php)
- key: The alias name for the class.
- value: The original class.

```php
'aliases' => array(
    'Server\Model\Post' => 'Wpp\Model\Post',
),
```

### `routes`

Registers routes

- key: route
- value: View class name

**Parameters**

`{name:pattern?}`

- `name`
- `:pattern`
- `?`

```php
'routes' => array(
    'migration/{name?}' => 'Migration',
    'customs/{digit:num}/{name}' => 'Index',
),
```

### `patterns`

Route patterns

```php
'patterns' => array(
    ':any' => '[^/]+',
    ':num' => '[0-9]+',
    ':all' => '.*',
    ':options' => function ($name) {
        return get_field($name, 'options');
    },
),
```
