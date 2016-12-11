# Global Template Objects

## `wp`

All defined functions can be accessed with the `wp` object, and the prefixes for the` wp_`, `wp_get_` functions can be omitted.

**Priority**

1. `$aliases`
2. `$wp->$method()`
3. `$method`
4. `wp_{$method}`
5. `wp_get_{$method}`
6. `{$custom_prefix}{$method}`

**Custom**

- `menus`

**Example**

| Twig | PHP |
|:--|:--|:--|
| `{{wp.head}}` | `<?php wp_head() ?>` | 
| `{{wp.redirect('url')}}` | `<?php wp_redirect('url') ?>` | 
| `{{wp.referer}}` | `<?php wp_get_referer() ?>` | 
| `{{wp.menus}}` | `<?php $wp->menus() ?>` | 

**`wp.key` vs `wp.key()`**

`wp.key` is initialized and cached on the first access, and the next call is the cached value.
`wp.key()` accesses the function every time.

## `is`

The function `is_`,` wp_is_` can be accessed via the `is` object.

**Priority**

1. `$aliases`
1. `is_{$method}`
2. `wp_is_{$method}`
3. `{$custom_prefix}{$method}`

**Filters**

`wpp_fn_is_aliases`

```php
function custom_fn_is_aliases($aliases)
{
    $aliases['err_404'] = 'is_404';
    return $aliases;
}
add_filter('wpp_fn_is_aliases', 'custom_fn_is_aliases');
```

`wpp_fn_is_prefix`

```php
function custom_fn_is_prefix($prefix)
{
    $prefix[] = 'wc_is_';
    return $prefix;
}
add_filter('wpp_fn_is_prefix', 'custom_fn_is_prefix');
```

**Example**

| Twig | PHP | 
|:--|:--|:--|
| `{{is.home}}` | `<?php is_home() ?>` | 
| `{{is.page(42)}}` | `<?php is_page(42) ?>` |
| `{{is.mobile}}` | `<?php wp_is_mobile() ?>` |
| `{{is.err_404}}` | `<?php is_404() ?>` | alias
| `{{is.valid_url('url')}}` | `<?php wc_is_valid_url('url') ?>` | prefix

## `wc`

All defined functions can be accessed with the `wc` object, and the prefixes for the` wc_`, `wc_get_`,` woocommerce_`, `get_woocommerce_`,` woocommerce_get_` functions can be omitted.

**Priority**

1. `$aliases`
2. `$wc->$method()`
3. `wc_{$method}`
4. `wc_get_{$method}`
5. `{$custom_prefix}{$method}`

**Filters**

- `wpp_fn_wc_aliases`
- `wpp_fn_wc_prefix`

**`wp` vs `wc`**

All defined functions can be accessed by `wp` and` wc`. However, the `wc` call is typically used in the WC template.

**Custom**

- `shop_url`
- `terms_url`
- `myaccount_url`
- `mini_cart`
- `print_notices`
- `cart`
- `checkout`

**Example**

| Twig | PHP 
|:--|:--|:--|
| `{{wc.price(123)}}` | `<?php wc_price(123) ?>` 
| `{{wc.cart_url}}` | `<?php wc_get_cart_url() ?>` 
| `{{wc.currency}}` | `<?php get_woocommerce_currency() ?>` 
| `{{wc.mini_cart}}` | `<?php woocommerce_mini_cart() ?>`
| `{{wc.print_notices}}` | `<?php $wc->print_notices() ?>`


## `options`

Get options value, you can also access the options page acf value.

**Priority**

1. `key`
2. `acf.key`


