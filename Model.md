**Example**

```php
$post = new Post;
$post->title = 'My Post';
$post->content = 'This is my post.';
$post->status = 'publish';
$post->type = 'post';
$post->template = 'Home';
$post->author = 1;
$post->date = date('Y-m-d H:i:s');

// ACF

$post->acf['text'] = 'Text';
$post->acf['textarea'] = 'Textarea';
$post->acf['repater'] = array(
    array('title' => 'Title 1'),
    array('title' => 'Title 2'),
);
// OR
$post->acf = array(
    'text' => 'Text',
    'textarea' => 'Textarea',
    'repater' => array(
        array('title' => 'Title 1'),
        array('title' => 'Title 2'),
    )
);

// Custom Meta

$post->meta['custom_field'] = 'Custom Text';
// OR
$post->meta = array(
    'custom_field' => 'Custom Text',
);

// Category

$post->tax['category'][] = 'Cat 1';
// OR
$post->tax['category'] = array('Cat 1', 'Cat 2');

// Taxonomy

$post->tax['custom_tax'][] = 'Tax 1';
// OR
$post->tax['custom_tax'] = array('Cat 1', 'Cat 2');

$post->save();
```