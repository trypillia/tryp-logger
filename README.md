<div align="center">

<img src="public/logo-squircle.svg" alt="tryp-logger" width="160" height="160" />

# tryp-logger

*A professional logging library for the Trypillia programming language.*

[![Run Tests](https://github.com/trypillia/tryp-logger/actions/workflows/test.yml/badge.svg)](https://github.com/trypillia/tryp-logger/actions/workflows/test.yml)
[![Test Coverage](https://img.shields.io/codecov/c/github/trypillia/tryp-logger?label=Test%20Coverage&logo=codecov)](https://app.codecov.io/gh/trypillia/tryp-logger)
[![License: CSSM Unlimited License v2.0](https://img.shields.io/badge/License-CSSM%20Unlimited%20License%20v2.0-blue.svg?logo=opensourceinitiative)](LICENSE)

[Features](#features) · [Installation](#installation) · [Usage](#usage) · [Contributing](#contributing)

---

</div>

**tryp-logger** provides structured, module-scoped logging for Trypillia applications. It supports log level filtering, direct file output, and built-in JSON serialization for seamless integration with centralized log management systems.

## Features

- **Object-Oriented API**: Create logger instances per module.
- **Log Levels**: Support for `DEBUG`, `INFO`, `WARN`, and `ERROR` levels with filtering.
- **JSON Formatting**: Built-in support for serializing logs to JSON for centralized log management (e.g. ELK, Datadog).
- **File Output**: Seamlessly write logs directly to a specified log file.

## Installation

You can install `tryp-logger` using the Trypillia Package Manager (`tryppm`):

```bash
tryppm install github:trypillia/tryp-logger
```

## Usage

```javascript
import "tryp_modules/autoload.try";
use TrypLogger.Logger;
use TrypLogger.LogLevel;

// Initialize loggers
let authLog = Logger("Auth");
let dbLog = Logger("Database");

// Configure file output and log level
dbLog.setFile("database.log");
dbLog.setLevel(LogLevel["WARN"]); // Only show WARN and ERROR

// Basic logging
authLog.info("User 'admin' logged in.");
authLog.debug("Token generated: 12345");

// JSON logging mode
let apiLog = Logger("API");
apiLog.enableJson(true);
apiLog.info("Request received: GET /users");

// Cleanup
dbLog.close();
```

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This project is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
