# Mayan KDE Theme

A dark theme for KDE Plasma 6 with a custom startup screen (splash screen).

![Preview](com.github.subhead.mayan/contents/previews/preview.png)

## Features

- **Dark Theme**: A cohesive dark color scheme for KDE Plasma 6
- **Custom Splash Screen**: Animated startup screen with logo and loading indicator
- **Desktop Layout**: Pre-configured panel layout with essential applets
- **Dependencies**: Automatically installs required themes and components

## Requirements

- KDE Plasma 6
- Kvantum (for theme support)
- Kvantum Manager (optional, for customization)

## Installation

### Method 1: Install from KDE Store

1. Open **System Settings**
2. Navigate to **Appearance** → **Global Themes**
3. Search for "mayan" or browse the KDE Store
4. Click **Install**

### Method 2: Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/subhead/mayan-kde.git
   cd mayan-kde
   ```

2. Install the theme:
   ```bash
   kpackagetool6 --type Plasma/LookAndFeel -i com.github.subhead.mayan
   ```

3. Apply the theme:
   - Open **System Settings**
   - Navigate to **Appearance** → **Global Themes**
   - Select "mayan" and click **Apply**

### Method 3: Using Kvantum

1. Install Kvantum:
   ```bash
   # Arch Linux / Manjaro
   sudo pacman -S kvantum
   
   # Ubuntu / Debian
   sudo apt install qt5-style-kvantum
   
   # Fedora
   sudo dnf install kvantum
   ```

2. Install the Kvantum theme:
   ```bash
   kvantummanager --install MacSequoia-Dark
   ```

3. Set Kvantum as the theme engine:
   ```bash
   kvantummanager --set MacSequoia-Dark
   ```

## Theme Components

### Global Theme (Look and Feel Package)

The theme includes:
- **Color Scheme**: `MacSequoiaDark`
- **Icon Theme**: `WhiteSur-dark`
- **Cursor Theme**: `WhiteSur-cursors`
- **Window Decoration**: `MacSequoia-Dark` (Aurorae)
- **Widget Style**: `kvantum-dark`

### Splash Screen

The startup screen features:
- Custom background image
- Animated loading indicator
- Logo display
- Smooth fade-in animation

### Desktop Layout

The default desktop layout includes:
- **Panel**: Top panel with:
  - Application menu (Kickoff)
  - App menu
  - System tray
  - Clock (Better Inline Clock)
  - Search (Milou)
- **Desktop**: Single desktop with analog clock widget

## Dependencies

The theme automatically installs these dependencies via KDE's package system:

- [MacSequoia Dark Color Scheme](https://kde-look.org/p/2170936)
- [MacSequoia Dark Plasma Theme](https://kde-look.org/p/2170947)
- [MacSequoia Dark Aurorae](https://kde-look.org/p/2170938)
- [MacSequoia Dark Wallpaper](https://kde-look.org/p/2170942)
- [MacSequoia Dark SDDM Theme](https://kde-look.org/p/2170940)
- [WhiteSur Dark Icons](https://kde-look.org/p/1405756)
- [WhiteSur Cursors](https://kde-look.org/p/1411743)

## Customization

### Changing Colors

1. Open **System Settings**
2. Navigate to **Appearance** → **Colors**
3. Select "MacSequoiaDark" and click **Edit**
4. Modify colors as desired
5. Click **Save**

### Modifying the Splash Screen

The splash screen is defined in [`com.github.subhead.mayan/contents/splash/Splash.qml`](com.github.subhead.mayan/contents/splash/Splash.qml).

To customize:
1. Edit the QML file
2. Update images in [`com.github.subhead.mayan/contents/splash/images/`](com.github.subhead.mayan/contents/splash/images/)
3. Reinstall the theme:
   ```bash
   kpackagetool6 --type Plasma/LookAndFeel -u com.github.subhead.mayan
   kpackagetool6 --type Plasma/LookAndFeel -i com.github.subhead.mayan
   ```

### Modifying the Desktop Layout

The desktop layout is defined in [`com.github.subhead.mayan/contents/layouts/org.kde.plasma.desktop-layout.js`](com.github.subhead.mayan/contents/layouts/org.kde.plasma.desktop-layout.js).

To customize:
1. Edit the JavaScript file
2. Reinstall the theme

## Troubleshooting

### Splash Screen Not Showing

1. Ensure the theme is properly installed:
   ```bash
   kpackagetool6 --type Plasma/LookAndFeel -l | grep mayan
   ```

2. Check if the splash screen is enabled:
   ```bash
   kwriteconfig5 --file kscreenlockerrc --group Greeter --group Wallpaper --group org.kde.image --group General --key Image /usr/share/wallpapers/Next/
   ```

### Theme Not Applying

1. Log out and log back in
2. Check for conflicting themes:
   ```bash
   kpackagetool6 --type Plasma/LookAndFeel -l
   ```
3. Remove conflicting themes:
   ```bash
   kpackagetool6 --type Plasma/LookAndFeel -r <package-name>
   ```

### Kvantum Issues

1. Ensure Kvantum is installed and configured:
   ```bash
   kvantummanager --version
   ```

2. Set the theme:
   ```bash
   kvantummanager --set MacSequoia-Dark
   ```

## Uninstallation

### Remove the Theme

```bash
kpackagetool6 --type Plasma/LookAndFeel -r com.github.subhead.mayan
```

### Remove Kvantum Theme

```bash
kvantummanager --remove MacSequoia-Dark
```

### Restore Default Theme

1. Open **System Settings**
2. Navigate to **Appearance** → **Global Themes**
3. Select "Breeze" or your preferred theme
4. Click **Apply**

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details.

## Credits

- **Author**: subhead (subhead@gmail.com)
- **Website**: https://github.com/subhead/mayan-kde
- **KDE Store**: https://kde-look.org/

## Support

If you encounter any issues or have questions:
- Open an issue on [GitHub](https://github.com/subhead/mayan-kde/issues)
- Visit the [KDE Store page](https://kde-look.org/) for community support

## Screenshots

### Splash Screen

![Splash Screen](com.github.subhead.mayan/contents/previews/splash.png)

### Desktop

![Desktop Preview](com.github.subhead.mayan/contents/previews/preview.png)

### Fullscreen Preview

![Fullscreen Preview](com.github.subhead.mayan/contents/previews/fullscreenpreview.jpg)
