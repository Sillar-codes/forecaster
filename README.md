# maui-weather

A small .NET MAUI weather app and Weather API client library.

This repository contains two projects:

- `WeatherAPI.Standard/` – a generated/standard WeatherAPI client library (models, controllers, HTTP wrappers).
- `WeatherApp/` – a .NET MAUI application that uses the client library to show current weather and forecasts.

## Features

- Cross-platform .NET MAUI UI (Windows, Android, iOS, MacCatalyst, Tizen)
- Weather data via the included `WeatherAPI.Standard` client
- Basic services for connectivity, storage, and location

## Repo layout (high level)

- `WeatherAPI.Standard/` — API client and models
	- `Controllers/` — API controller classes
	- `Http/` — HTTP client, request/response helpers
	- `Models/` — data models (Current, Forecast, Location, etc.)
- `WeatherApp/` — MAUI app
	- `View/`, `ViewModel/`, `Services/` — app UI and services
	- `Platforms/` — platform-specific files

## Prerequisites

- .NET 7 SDK (or matching SDK used by the solution)
- MAUI workloads installed (for CLI: `dotnet workload install maui`)
- Visual Studio 2022/2023 with MAUI support (recommended) or use the `dotnet` CLI

## Setup

1. Clone the repo:

```bash
git clone <repo-url>
cd maui-weather
```

2. Restore and build:

```bash
dotnet restore
dotnet build -c Debug
```

3. API key

The Weather API client expects configuration in the API client's configuration file. See `WeatherAPI.Standard/Configuration.cs` for where to set the API key or other client options. You can set it directly there for quick local testing, or wire it from secure configuration/environment variables for production.

## Running the app

- Recommended: open `WeatherApp/WeatherApp.sln` in Visual Studio and run on your target platform (Windows, Android emulator/device, iOS simulator/device, etc.).

- CLI examples (platform-specific):

Run on Android (requires emulator/device and MAUI workloads):

```bash
dotnet build -t:Run -f net7.0-android -c Debug
```

Run on Windows (if supported on your machine):

```bash
dotnet build -t:Run -f net7.0-windows10.0.19041.0 -c Debug
```

Note: Running MAUI apps via CLI may require additional setup (emulators, device pairing, appropriate SDKs). Visual Studio provides the smoothest experience.

## Development notes

- The sample app demonstrates how to use the `WeatherAPI.Standard` client. Look at `WeatherApp/Services/WeatherService.cs` for integration examples with the client library.
- Helper utilities are in `WeatherAPI.Standard/Utilities/`.

## Contributing

Contributions are welcome. Please open issues for bugs or feature requests and submit pull requests for changes.

## License

Specify your license here (e.g., MIT). If you don't intend to publish a license, add a brief copyright notice.

---

If you'd like, I can:

- Add a short badge header (build/nuget) and example screenshots.
- Add exact instructions to wire an API key into `WeatherApp` (I can inspect the Configuration and WeatherService files and implement an environment-variable/config-based approach).

Tell me which of those (if any) you'd like next.

