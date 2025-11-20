# iOS PWA Installation Guide

This guide helps you install the Soroban Mental Arithmetic app as a Progressive Web App (PWA) on your iPhone or iPad for the best experience.

## Why Install as PWA?

✅ **Full-screen experience** - No browser UI clutter  
✅ **Faster loading** - Cached for offline use  
✅ **Home screen icon** - Launch like a native app  
✅ **Better performance** - Optimized for standalone mode  
✅ **Persistent sessions** - Keep your progress

## Installation Steps (iOS/iPadOS)

### Step 1: Open in Safari

1. Open Safari browser on your iPhone/iPad
2. Navigate to your Soroban app URL (e.g., `https://your-app.web.app`)
3. Allow the page to fully load

**Important:** You MUST use Safari. Chrome/Firefox on iOS don't support PWA installation.

### Step 2: Add to Home Screen

1. Tap the **Share button** (square with arrow pointing up)
   - On iPhone: Bottom center of screen
   - On iPad: Top right corner

2. Scroll down the share sheet

3. Tap **"Add to Home Screen"**
   - Look for the icon with a plus (+) inside a square

4. Customize the name if desired (default: "Soroban")

5. Tap **"Add"** in the top right corner

### Step 3: Launch the App

1. Return to your home screen
2. Find the Soroban icon (blue abacus design)
3. Tap to launch

The app will open in full-screen mode without Safari's URL bar!

## Verifying Standalone Mode

When properly installed, you should see:
- ✅ No Safari UI (URL bar, navigation buttons)
- ✅ Status bar matches app theme color (blue)
- ✅ Full-screen content from edge to edge
- ✅ App remains open when switching apps

## Features Available Offline

Once installed, these features work without internet:
- All training modes
- Soroban board
- Settings and customization
- Voice synthesis (built-in voices)
- Progress tracking
- Statistics

**Requires internet:**
- Online leaderboards
- Updating content
- Voice recognition (on some devices)

## Troubleshooting

### "Add to Home Screen" option not showing

**Solutions:**
- Ensure you're using Safari (not Chrome/Firefox)
- Update iOS to latest version
- Clear Safari cache: Settings → Safari → Clear History and Website Data
- Try reloading the page

### App not opening in standalone mode

**Solutions:**
- Delete the icon and reinstall
- Ensure you tapped "Add to Home Screen", not "Add Bookmark"
- Check if  you have enough storage space

### PWA not updating

**Solutions:**
1. Delete app from home screen
2. In Safari, go to Settings → Safari → Advanced → Website Data
3. Find and remove your app's data
4. Reinstall from Safari

### Voice features not working

**Solutions:**
- Grant microphone permission: Settings → Safari → Microphone
- Check if voice recognition is enabled in Settings → Soroban
- Try restarting the app

## iOS-Specific Tips

### Safe Area

The app respects iOS safe areas (notch, home indicator). Content won't be hidden behind these elements.

### Dark Mode

The app automatically adapts to your iOS dark mode setting:
- Settings → Display & Brightness → Dark

### Haptic Feedback

Enable vibration feedback:
- App Settings → UI Settings → Haptic Feedback

### Split View (iPad)

On iPad, you can use Soroban in Split View:
1. Open Soroban in standalone mode
2. Swipe up from bottom to open Dock
3. Drag another app to the side

### Siri Shortcuts (Future Feature)

Coming soon: Add Siri shortcuts for:
- "Start Soroban training"
- "Open Flash Anzan mode"
- "Check my progress"

## Updating the App

### Automatic Updates

When you open the PWA and there's a new version:
1. You'll see a notification: "Update available"
2. Tap "Update" to refresh
3. App will reload with latest version

### Manual Update

Force an update:
1. Open the app
2. Pull down to refresh (swipe down from top)
3. Or: Delete and reinstall from Safari

## Uninstalling

To remove the app:
1. Long-press the Soroban icon on home screen
2. Tap "Remove App"
3. Choose "Delete App"

This removes the icon but keeps your data in Safari storage.

To fully clear data:
- Settings → Safari → Advanced → Website Data → Remove All

## Permissions

The app may request:
- **Microphone**: For voice answer input (optional)
- **Notifications**: For training reminders (optional, not yet implemented)

Manage permissions:
- Settings → Safari → Camera/Microphone/Notifications

## Storage

Typical storage usage:
- App cache: ~5-10 MB
- User data: <1 MB
- Total: ~10-15 MB

Check storage:
- Settings → General → iPhone Storage → Safari → Website Data

## Best Practices

1. **Keep iOS updated** for best PWA support
2. **Grant microphone permission** if using voice input
3. **Enable notifications** for training reminders (coming soon)
4. **Backup your data** regularly (Settings → Export Data)
5. **Use in landscape mode** on tablets for larger Soroban board

## Comparison: PWA vs Native App

| Feature | PWA | Native App |
|---------|-----|------------|
| Installation | One-tap from Safari | App Store download |
| Storage | ~10 MB | ~50-100 MB |
| Updates | Automatic, instant | Manual, App Store review |
| Offline | ✅ Full support | ✅ Full support |
| Permissions | Limited | Full access |
| Performance | Excellent | Excellent |

## Support

Having issues? Try these resources:
1. Check [README.md](./README.md) for general troubleshooting
2. Visit our GitHub Issues page
3. Contact support (if available)

## Video Tutorial

(Coming soon: GIF demonstration of installation process)

---

Enjoy your Soroban training! 🧮📱
