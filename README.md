# HTTP Tool

A lightweight, single-file HTTP client tool for testing API endpoints. Built with vanilla HTML, CSS, and JavaScript - no external dependencies required.

**[→ Open HTTP Tool](https://tcboni.github.io/http-tool/)**

## Features

- **Single HTML File**: Everything is contained in one file - HTML, CSS, and JavaScript
- **No External Dependencies**: No libraries or frameworks needed
- **Modern Dark Theme**: Clean, professional dark interface
- **CORS Proxy Support**: Multiple proxy options to bypass CORS restrictions
- **Request Configuration**:
  - Multiple HTTP methods (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS)
  - Custom headers with add/remove functionality
  - Request body editor
  - Default headers (Cache-Control, Pragma, Accept, Cookie, User-Agent)
- **Response Display**:
  - Status code with color-coded badges
  - Real-time response time tracking
  - Response headers in a compact, readable table
  - Formatted response body
- **Loading States**: Animated skeleton loaders while fetching requests
- **Keyboard Shortcuts**: Press Enter in input fields to submit requests

## Usage

Simply open `index.html` in any modern web browser. No installation or setup required.

### Making Requests

1. Select an HTTP method from the dropdown
2. Enter the URL endpoint
3. Optionally configure headers (default headers are pre-filled)
4. Optionally add a request body (for POST, PUT, PATCH requests)
5. Select a proxy mode (if needed to bypass CORS)
6. Click "Send Request" or press Enter

### Proxy Modes

- **JS Fetch**: Direct fetch requests (no proxy)
- **CorsProxy.io (Public proxy)**: Default proxy option
- **AllOrigins (Public proxy)**: Alternative proxy service
- **CodeTabs (Public proxy)**: Alternative proxy service

## Default Headers

The tool includes these default headers:
- `Cache-Control: no-cache`
- `Pragma: no-cache`
- `Accept: */*`
- `Cookie:` (empty by default)
- `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36`

## Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript
- Fetch API
- CSS Flexbox

## License

This project is open source and available for personal and commercial use.

## Contributing

Contributions, issues, and feature requests are welcome!
