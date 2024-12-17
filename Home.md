Welcome to the php-wp-plugin-dev wiki!

# PDAVAP

# Action Hooks
## List of action hooks
1. admin_notices
2. wp_dashboard_setup

### 1. admin_notices
used to show notices in admin dashboard and following are the types of the admin notices
1. notice-success
2. notice-warning
3. notice-error
4. notice-inofo

#### usage
`<div class="notice notice-success is-dismissible"><p>success notice</p></div>`

### 2. wp_dashboard_setup
callback will use wp function `wp_add_dashboard_widget` with following three mandatory parameter

1. widget id
2. widget name
3. callback which actually return markup for the widget

# Filter Hooks
## List of filter hooks