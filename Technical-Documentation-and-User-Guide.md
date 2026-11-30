# CampusWeather – Technical Documentation and User Guide

## 1. System Architecture

CampusWeather is an Android application developed using MIT App Inventor. It communicates directly with external Open-Meteo services to retrieve geographical and weather information.

The application does not require a separate custom backend server.

### Application Workflow

The application follows this workflow:

1. User enters a city name.
2. The application validates the input.
3. The Geocoding API receives the city name.
4. The API returns the location's latitude and longitude.
5. The application sends the coordinates to the Weather Forecast API.
6. The API returns current weather information in JSON format.
7. The application processes the response.
8. The weather information and recommendations are displayed.

## 2. Development Environment

The application was developed using the following technologies:

| Technology | Description |
|---|---|
| MIT App Inventor | Visual Android development platform |
| Designer | Used to create the application interface |
| Blocks Editor | Used to implement application logic |
| Web Component | Used to communicate with external APIs |
| TinyDB | Local storage component included in the project |
| Android | Target application platform |

## 3. API Integration

CampusWeather uses two Open-Meteo API services.

### 3.1 Geocoding API

**Endpoint:**

`https://geocoding-api.open-meteo.com/v1/search`

**Purpose:** Converts a city name into geographical coordinates.

The application sends the city name and extracts:

- Location name
- Latitude
- Longitude

Example request:

`https://geocoding-api.open-meteo.com/v1/search?name=New%20York&count=1&language=en&format=json`

### 3.2 Weather Forecast API

**Endpoint:**

`https://api.open-meteo.com/v1/forecast`

**Purpose:** Retrieves current weather information using geographical coordinates.

The application requests:

- `temperature_2m`
- `relative_humidity_2m`
- `apparent_temperature`
- `precipitation`
- `weather_code`

Example request:

`https://api.open-meteo.com/v1/forecast?latitude=40.7143&longitude=-74.006&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code&timezone=auto`

### 3.3 Data Processing

Both APIs return JSON responses.

The application uses MIT App Inventor JSON decoding blocks to extract the required information.

The extracted values are assigned to application variables and displayed through the corresponding interface labels.

## 4. How to Use CampusWeather

Follow these steps to use the application:

1. Launch CampusWeather on an Android device.
2. Locate the city search field.
3. Enter the name of the city you want to check.
4. Select the Search button.
5. Wait for the application to retrieve the weather information.
6. Review the displayed temperature, feels-like temperature, humidity, precipitation, and weather condition.
7. Read the recommendation provided by the application.

**Note:** An active internet connection is required to retrieve weather information.

## 5. Installation Guide

The Android application is distributed as an APK file.

### Installation Steps

1. Obtain the `CampusWeather.apk` file from the project repository or the published download location.
2. Transfer the APK to an Android device if necessary.
3. Open the APK file.
4. If prompted, allow installation from the source being used.
5. Follow the Android installation instructions.
6. Open CampusWeather after installation.

The exact installation prompts may vary depending on the Android version and device settings.

### Development Project

The `.aia` file is the editable MIT App Inventor project.

To inspect or modify the application:

1. Visit https://ai2.appinventor.mit.edu/
2. Sign in to MIT App Inventor.
3. Select **Projects**.
4. Select **Import project (.aia) from my computer**.
5. Choose the CampusWeather AIA file.
6. Open the imported project to view its interface and programming blocks.

## 6. Application Components

The application includes the following interface and programming components:

| Component | Purpose |
|---|---|
| TXT_City | Accepts the city name |
| BTN_Search | Starts the weather search |
| LBL_City | Displays the selected city |
| LBL_Condition | Displays the weather condition |
| LBL_Temperature | Displays the current temperature |
| LBL_FeelsLike | Displays apparent temperature |
| LBL_Humidity | Displays relative humidity |
| LBL_Precipitation | Displays precipitation |
| LBL_Advice | Displays weather recommendations |
| VA_WeatherCard | Organizes weather information |
| WEB_Geocoding | Communicates with the Geocoding API |
| WEB_Weather | Communicates with the Weather API |
| NOTIFY_App | Displays application notifications |

Additional non-visible components may be included in the MIT App Inventor project.

## 7. Error Handling and Limitations

CampusWeather depends on external APIs and an active internet connection.

The following situations may affect application operation:

- No internet connection.
- External API service unavailable.
- City name not recognized.
- Invalid or unsuccessful API response.
- Network delays.

The application includes basic input validation and API response handling.

## 8. Project Files

The GitHub repository is organized to contain the following resources:

```text
CampusWeather/
│
├── app/
│   ├── CampusWeather.aia
│   └── CampusWeather.apk
│
├── docs/
│   ├── Project-Outline.md
│   ├── API-Documentation.md
│   ├── Testing-Report.md
│   └── screenshots/
│
├── README.md
├── CHANGELOG.md
└── .gitignore
```

Only files that have actually been created and added should appear in the repository.

## 9. Screenshots

Application screenshots should be included to demonstrate the interface and operation.

Recommended screenshots:

- Application home screen.
- City search screen.
- Retrieved weather information.
- Weather recommendation display.

## 10. References

MIT App Inventor: https://appinventor.mit.edu/

MIT App Inventor Documentation: https://ai2.appinventor.mit.edu/reference/

Open-Meteo: https://open-meteo.com/

Open-Meteo Geocoding API: https://open-meteo.com/en/docs/geocoding-api

Open-Meteo Weather Forecast API: https://open-meteo.com/en/docs

---

**End of Technical Documentation and User Guide**