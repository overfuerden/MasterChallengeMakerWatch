# 🕒 Local Time Lookup – World Clock

A lightweight, single-file web application to check the current local time, date, and time difference for any city worldwide—built with zero dependencies, no build step, and no backend server required.

## ✨ Features

- **Local Device Clock:** Displays your current time, date, IANA time zone, and UTC offset in real time.
- **Global City Search:** Resolves city time zones via the free [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), with optional country filtering to disambiguate duplicate city names.
- **Instant Time Difference:** Automatically calculates the exact hour and minute offset relative to your local clock.
- **Alternative Matches:** Lists additional matching cities so you can switch between them with a single click.
- **Built-In Offline Fallback:** Automatically falls back to your browser's native IANA time zone database (including common city aliases) if the network is unavailable.
- **Automatic Dark & Light Mode:** Adapts seamlessly to system appearance preferences via `prefers-color-scheme`.

## 🚀 Deployment (GitHub Pages)

Because the entire project lives inside a single `index.html` file, it can be hosted directly with zero configuration:

1. Upload `index.html` to your GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose the `main` branch (`/ (root)` folder) and click **Save**.

Your site will be live shortly at `https://<your-username>.github.io/<repository-name>/`.

## 🛠️ Local Usage

Simply open `index.html` in any modern web browser. No local web server is required.

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT) and is free to use, modify, and distribute.
