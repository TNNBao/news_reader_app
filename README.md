# News Reader App

A basic Flutter project that works with REST APIs.

## Features

- Fetch news from [NewsAPI.org](https://newsapi.org/)
- Display news list using `FutureBuilder`
- Handle loading, error, and empty states
- View article details
- Open article in browser
- Pull to refresh with `RefreshIndicator`

## Install and run the app

### 1. Clone project

```bash
git clone https://github.com/TNNBao/news_reader_app.git
cd news_reader_app
```

### 2. Create API key

- Go to https://newsapi.org/ → Sign up/Login → Get free API key
- At the root directory (same level as pubspec.yaml), create a file named .env:

```bash
NEWS_API_KEY=your_api_key_here
```

### 3. Install packages

```bash
flutter pub get
```

### 4. Run the app

```bash
flutter run
```

- Select a device from the list to launch the app.
