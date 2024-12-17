Welcome to the php-wp-plugin-dev wiki!

# PDAVAP

# Action Hooks
## List of action hooks
1. admin_notices
2. wp_dashboard_setup
3. add_shortcode

### 1. admin_notices
used to show notices in admin dashboard and following are the types of the admin notices
1. notice-success
2. notice-warning
3. notice-error
4. notice-info

#### usage
`<div class="notice notice-success is-dismissible"><p>success notice</p></div>`

### 2. wp_dashboard_setup
callback will use wp function `wp_add_dashboard_widget` with following three mandatory parameter

1. widget id
2. widget name
3. callback which actually return markup for the widget

### 3. shortcode
A shortcode is a simple code snippet enclosed in square brackets that you can insert into your WordPress posts, pages, or text widgets and custom post types to add specific content or functionality. It's a way to add complex elements without needing to write a lot of HTML or PHP code. Generally used to add content or functionality for the following purpose
1. Embedding media e.g Video and Audio
2. Creating Gallery
3. Adding Buttons
4. Display Forms
5. Custom Content

#### How Shortcodes Work
1. Creation: Shortcodes are typically created by plugins or themes.   
2. Insertion: You insert the shortcode into your content.   
3. Processing: WordPress recognizes the shortcode and processes it.   
4. Output: The processed content is displayed on your website.

#### Key Benefits of Shortcodes:

1. Ease of Use: Simple to use, even for non-technical users.
2. Enhanced Functionality: Add complex features without coding.
3. Consistency: Ensure consistent formatting and style across your website.
4. Reusability: Use the same shortcode multiple times.


# Filter Hooks
## List of filter hooks