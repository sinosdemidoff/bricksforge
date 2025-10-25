# Bricksforge

```
██████╗ ██████╗ ██╗ ██████╗██╗  ██╗███████╗███████╗ ██████╗ ██████╗  ██████╗ ███████╗
██╔══██╗██╔══██╗██║██╔════╝██║ ██╔╝██╔════╝██╔════╝██╔═══██╗██╔══██╗██╔════╝ ██╔════╝
██████╔╝██████╔╝██║██║     █████╔╝ ███████╗█████╗  ██║   ██║██████╔╝██║  ███╗█████╗  
██╔══██╗██╔══██╗██║██║     ██╔═██╗ ╚════██║██╔══╝  ██║   ██║██╔══██╗██║   ██║██╔══╝  
██████╔╝██║  ██║██║╚██████╗██║  ██╗███████║██║     ╚██████╔╝██║  ██║╚██████╔╝███████╗
╚═════╝ ╚═╝  ╚═╝╚═╝ ╚═════╝╚═╝  ╚═╝╚══════╝╚═╝      ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

A powerful set of tools to extend the Bricks Builder functionality for WordPress.

## Overview

Bricksforge is a comprehensive WordPress plugin designed to enhance the capabilities of Bricks Builder with advanced tools, elements, and functionality. It provides developers and designers with powerful extensions to create more dynamic and feature-rich websites.

### Key Features

- **🎨 Animations**: Advanced animation capabilities for enhanced user experiences
- **🎯 Global Classes**: Reusable CSS classes across your entire website
- **🧠 Conditional Logic**: Smart content display based on user conditions
- **🧩 Custom Elements**: Extended library of specialized Bricks elements
- **📝 Form Submissions**: Advanced form handling and submission management
- **📊 Dynamic Data**: Dynamic content integration and data binding
- **💌 Email Designer**: Visual email template creation and customization
- **🤖 AI Integration**: AI-powered features for enhanced productivity
- **📱 Mega Menu**: Advanced navigation menu capabilities
- **🎭 Popups**: Sophisticated popup and modal management
- **🛠️ Backend Designer**: Customize the WordPress admin interface
- **🌐 WooCommerce Integration**: Enhanced e-commerce functionality
- **🚀 Parallax Effects**: Smooth parallax scrolling animations
- **✨ Page Transitions**: Smooth page-to-page transitions
- **🔧 Admin Pages**: Custom admin page creation
- **🌍 External API Loops**: Integration with external data sources
- **🛡️ Maintenance Mode**: Professional maintenance page functionality

## Plugin Information

- **Version**: 3.1.6
- **Author**: Daniele De Rosa - Bricksforge
- **License**: GPL2
- **Text Domain**: bricksforge
- **Requires**: WordPress 4.0+, PHP 8.0+, Bricks Builder 1.5.1+
- **Tested up to**: WordPress 6.5.3

## Requirements

- **WordPress**: 4.0 or higher
- **PHP**: 8.0 or higher
- **Bricks Builder**: Version 1.5.1 or higher (Required)
- Modern web browser with JavaScript enabled

## Installation

### Manual Installation

1. Ensure you have Bricks Builder version 1.5.1 or higher installed
2. Upload the plugin files to `/wp-content/plugins/bricksforge/` directory
3. Activate the plugin through the 'Plugins' screen in WordPress
4. Navigate to the "Bricksforge" page under the "Bricks" menu
5. Configure your desired tools and settings

### WordPress Admin Installation

1. Go to Plugins → Add New in your WordPress admin
2. Upload the plugin zip file
3. Install and activate the plugin
4. Follow the setup instructions

## File Structure

```
bricksforge/
├── assets/                 # Plugin assets (CSS, JS, images)
├── includes/              # Core plugin functionality
│   ├── animations/        # Animation system
│   ├── elements/          # Custom Bricks elements
│   ├── global-classes/    # Global CSS classes management
│   ├── conditional-logic/ # Conditional display logic
│   ├── form-submissions/  # Form handling system
│   ├── dynamic-data/      # Dynamic content system
│   ├── email-designer/    # Email template designer
│   ├── ai/               # AI integration features
│   ├── popups/           # Popup management
│   ├── mega-menu/        # Advanced menu system
│   ├── backend-designer/ # Admin interface customization
│   ├── woocommerce/      # WooCommerce extensions
│   ├── parallax/         # Parallax effects
│   ├── page-transitions/ # Page transition effects
│   ├── admin-pages/      # Custom admin pages
│   ├── maintenance/      # Maintenance mode
│   └── vendor/           # Third-party libraries
├── plugin.php            # Main plugin file
└── README.txt           # WordPress plugin readme
```

## Configuration

### Module Activation

Bricksforge uses a modular approach where you can enable/disable specific tools:

1. Go to **Bricks** → **Bricksforge** in your WordPress admin
2. Select the tools you want to activate
3. Configure individual module settings
4. Save your changes

### Available Modules

| Module | Description | ID |
|--------|-------------|----|  
| Animations | Advanced animation capabilities | 1 |
| Conditional Logic | Smart content display logic | 2 |
| Mega Menu | Advanced navigation menus | 3 |
| Maintenance Mode | Professional maintenance pages | 4 |
| Backend Designer | Customize WordPress admin | 9 |
| Global Classes | Reusable CSS classes | 10 |
| Form Submissions | Advanced form handling | 11 |
| Dynamic Data | Dynamic content integration | 12 |
| Email Designer | Visual email templates | 13 |
| AI Integration | AI-powered features | 14 |
| Parallax Effects | Smooth parallax animations | 15 |
| Page Transitions | Smooth page transitions | 16 |
| Admin Pages | Custom admin page creation | 17 |
| External API Loops | External data integration | 18 |

## Advanced Features

### Cron Jobs
The plugin includes automated cleanup functionality for temporary files, running hourly to maintain optimal performance.

### Update System
Integrated update checker for automatic plugin updates (requires license key).

### White Label Support
Customization options for branding and white-label implementations.

### Multi-language Support
Full internationalization support with translation-ready codebase.

## Development

### Constants
The plugin defines several constants for paths and configuration:
- `BRICKSFORGE_VERSION`
- `BRICKSFORGE_PATH` 
- `BRICKSFORGE_URL`
- `BRICKSFORGE_ASSETS`
- `BRICKSFORGE_UPLOADS_DIR`

### Hooks and Filters
Extensive hook system for developers to extend functionality.

### Autoloader
Custom autoloader for ProForms actions and components.

## Compatibility

- **Bricks Builder**: Full integration and compatibility
- **WooCommerce**: Enhanced e-commerce functionality when WooCommerce is active
- **WPML**: Multi-language website support
- **WordPress Multisite**: Compatible with multisite installations

## Security

- Secure file handling with proper validation
- CSRF protection for admin actions
- Sanitized input/output processing
- Secure temporary file management

## Performance

- Modular loading - only active modules are loaded
- Optimized asset loading
- Automatic cleanup of temporary files
- Efficient caching mechanisms

## Support & Documentation

For comprehensive documentation, tutorials, and support:
- **Official Website**: [bricksforge.io](https://www.bricksforge.io)
- **Changelog**: [Version Changelog](https://bricksforge.io/version-changelog/)
- **Documentation**: Available on the official website

## License

This plugin is licensed under the GNU General Public License v2.0 or later. See the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

---

*Copyright (c) 2025 Daniele De Rosa – Bricksforge. All rights reserved.*

*Built with ❤️ for the Bricks Builder community*