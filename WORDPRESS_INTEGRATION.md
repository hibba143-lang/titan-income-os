# WordPress Integration Guide for Titan Income OS

This guide shows you how to integrate Titan Income OS into your WordPress website.

## Method 1: Simple Iframe Embedding (Recommended)

### Step 1: Deploy Your App
First, deploy your Titan Income OS to a hosting service:
- **Vercel**: `npx vercel` (recommended)
- **Netlify**: Connect your GitHub repository
- **Self-hosted**: `npm run build && npm start`

### Step 2: Add to WordPress Page

#### Option A: Using Custom HTML Block
1. Edit your WordPress page
2. Add a "Custom HTML" block
3. Paste this code:

```html
<iframe 
  src="https://your-app-domain.com/dashboard" 
  width="100%" 
  height="800px"
  frameborder="0"
  style="border: none; border-radius: 8px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);"
></iframe>
```

#### Option B: Using Shortcode (if you have the plugin)
```html
[titan_income_os url="https://your-app-domain.com/dashboard" height="800"]
```

### Step 3: Responsive Styling
Add this CSS to your WordPress Customizer (Appearance → Customize → Additional CSS):

```css
.titan-income-os-container iframe {
    width: 100%;
    border: none;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    min-height: 800px;
}

@media (max-width: 768px) {
    .titan-income-os-container iframe {
        min-height: 1200px;
    }
}
```

## Method 2: WordPress Plugin Installation

### Step 1: Install the Plugin
1. Copy the `wordpress-plugin` folder to your WordPress plugins directory
2. Go to WordPress Admin → Plugins → Add New
3. Click "Upload Plugin" and select the zipped plugin folder
4. Activate the plugin

### Step 2: Use the Shortcode
In any WordPress page or post, use:
```html
[titan_income_os url="https://your-app-domain.com/dashboard" height="800"]
```

## Method 3: Gutenberg Block Integration

### Step 1: Install the Plugin
Same as Method 2

### Step 2: Use the Block Editor
1. Edit your page with Gutenberg
2. Search for "Titan Income OS" block
3. Add it to your page
4. Configure the URL and height in the block settings

## Method 4: REST API Integration

For advanced users who want to display data directly in WordPress:

### Step 1: Enable CORS in Your Next.js App
Add this to `next.config.js`:

```javascript
module.exports = {
  async headers() {
    return [
      {
        source: '/api/wordpress',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: '*' },
          { key: 'Access-Control-Allow-Methods', value: 'GET,OPTIONS' },
        ],
      },
    ]
  },
}
```

### Step 2: WordPress PHP Integration
Add this to your WordPress theme's `functions.php`:

```php
function get_titan_income_data($type) {
    $response = wp_remote_get('https://your-app-domain.com/api/wordpress?type=' . $type);
    
    if (is_wp_error($response)) {
        return null;
    }
    
    $body = wp_remote_retrieve_body($response);
    return json_decode($body, true);
}

// Example usage in template
function display_income_summary() {
    $data = get_titan_income_data('summary');
    
    if ($data) {
        echo '<div class="income-summary">';
        echo '<p>Income: $' . number_format($data['totalIncome'], 2) . '</p>';
        echo '<p>Expenses: $' . number_format($data['totalExpenses'], 2) . '</p>';
        echo '<p>Profit: $' . number_format($data['netProfit'], 2) . '</p>';
        echo '</div>';
    }
}
```

## Security Considerations

### 1. Authentication
- The iframe method handles authentication automatically
- For API integration, ensure proper authentication tokens

### 2. Domain Restrictions
Consider restricting iframe embedding to specific domains:

```javascript
// In your Next.js app
if (typeof window !== 'undefined') {
  const allowedDomains = ['your-wordpress-site.com'];
  const referer = document.referrer;
  
  if (!allowedDomains.some(domain => referer.includes(domain))) {
    // Redirect or show error
  }
}
```

### 3. SSL Certificate
Ensure your deployed app uses HTTPS for secure embedding

## Customization Options

### 1. Branding
You can customize the app appearance for WordPress embedding:

```css
/* WordPress-specific styles */
.wordpress-embed .navbar {
    display: none; /* Hide navigation in iframe */
}

.wordpress-embed .container {
    padding: 1rem;
}
```

### 2. Data Filtering
Pass parameters through the iframe URL:

```html
<iframe src="https://your-app-domain.com/dashboard?embed=true&theme=wordpress"></iframe>
```

Then in your Next.js app:

```javascript
// Check for embed mode
const isEmbed = searchParams.get('embed') === 'true';
```

## Troubleshooting

### Common Issues

1. **Blank iframe**: Check browser console for CORS errors
2. **Authentication issues**: Ensure cookies are being sent cross-origin
3. **Responsive problems**: Adjust height values in CSS
4. **Performance**: Consider lazy loading the iframe

### Debug Mode
Add this to your iframe for debugging:

```html
<iframe src="https://your-app-domain.com/dashboard?debug=true"></iframe>
```

## Mobile Optimization

For mobile users, consider:

```html
<iframe 
  src="https://your-app-domain.com/dashboard?mobile=true"
  width="100%" 
  height="1200px"
  frameborder="0"
></iframe>
```

And in your Next.js app:

```javascript
const isMobile = searchParams.get('mobile') === 'true';
```

## Performance Tips

1. **Lazy Loading**: Add `loading="lazy"` to iframe
2. **Caching**: Enable browser caching for static assets
3. **CDN**: Use a CDN for your deployed app
4. **Compression**: Enable gzip compression

## Support

For WordPress integration issues:
1. Check browser console for errors
2. Verify your app is deployed and accessible
3. Test the iframe URL directly in browser
4. Ensure SSL certificates are valid

## Example WordPress Page

Here's a complete example of a WordPress page integrating Titan Income OS:

```html
<!-- WordPress Page Content -->
<div class="entry-content">
    <h2>Financial Dashboard</h2>
    <p>Track your income, expenses, and crypto portfolio in real-time.</p>
    
    <div class="titan-income-os-container">
        <iframe 
            src="https://your-app-domain.com/dashboard" 
            width="100%" 
            height="800px"
            frameborder="0"
            loading="lazy"
            style="border: none; border-radius: 8px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);"
        ></iframe>
    </div>
    
    <h3>Features</h3>
    <ul>
        <li>Real-time income tracking</li>
        <li>Expense management</li>
        <li>Crypto portfolio monitoring</li>
        <li>Project management tools</li>
    </ul>
</div>
```

This integration method provides the best balance of functionality, security, and ease of maintenance for WordPress users.
