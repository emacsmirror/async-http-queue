# Async HTTP Queue Fetch URLs

Lightweight, parallel HTTP fetching library for Emacs using `url-retrieve` with configurable concurrency limits.

## Features

- Parallel downloads with configurable concurrency (default: 5)
- Automatic timeout handling (default: 10 seconds)
- Custom parser support (default: `json-parse-buffer`)
- Progress tracking for large batches
- Error handling per request
- Maintains original URL order in results

## Requirements

Emacs 28.1 or later.

## Installation

### use-package with :vc (Emacs 29+)

```el
(use-package async-http-queue-fetch-urls
  :vc (:url "https://git.andros.dev/andros/async-http-queue-fetch-urls-el"
       :rev :newest))
```

### use-package with :load-path

```el
(use-package async-http-queue-fetch-urls
  :load-path "/path/to/async-http-queue-fetch-urls-el")
```

### Manual

Clone the repository and add to your `load-path`:

```bash
git clone https://git.andros.dev/andros/async-http-queue-fetch-urls-el.git
```

Then in your config:

```el
(add-to-list 'load-path "/path/to/async-http-queue-fetch-urls-el")
(require 'async-http-queue-fetch-urls)
```

## Usage

### Basic JSON API Example

```el
(async-http-queue-fetch-urls
 '("https://api.example.com/posts/1"
   "https://api.example.com/posts/2"
   "https://api.example.com/posts/3")
 :callback (lambda (results)
             (message "Got %d results" (length results))
             (dolist (result results)
               (when result
                 (message "Title: %s" (alist-get 'title result))))))
```

### Custom Concurrency and Timeout

```el
(async-http-queue-fetch-urls
 my-url-list
 :max-concurrent 10
 :timeout 20
 :callback (lambda (results)
             (message "Fetched %d URLs" (length results))))
```

### Raw Text Instead of JSON

```el
(async-http-queue-fetch-urls
 '("https://example.com/page1.html"
   "https://example.com/page2.html")
 :parser nil  ; Return raw text
 :callback (lambda (results)
             (dolist (html results)
               (when html
                 (message "Page length: %d chars" (length html))))))
```

### Custom Parser

```el
(async-http-queue-fetch-urls
 '("https://example.com/data.xml")
 :parser (lambda ()
           (libxml-parse-xml-region (point) (point-max)))
 :callback (lambda (results)
             (message "Parsed XML: %S" results)))
```

### Error Handling

```el
(async-http-queue-fetch-urls
 my-urls
 :callback (lambda (results)
             (let ((successful (seq-filter #'identity results)))
               (message "Successfully fetched %d/%d URLs"
                        (length successful)
                        (length results))))
 :error-callback (lambda (url)
                   (message "Failed to fetch: %s" url)))
```

## API

### async-http-queue-fetch-urls

```
(async-http-queue-fetch-urls URLS &key CALLBACK ERROR-CALLBACK MAX-CONCURRENT TIMEOUT PARSER)
```

Fetch URLS asynchronously in parallel and call CALLBACK with results.

**Parameters:**

- `URLS` - List of URL strings to fetch
- `:callback` - Function called with vector of results when complete. Failed requests are represented as `nil`
- `:error-callback` - Optional function called for each failed URL with the URL as argument
- `:max-concurrent` - Maximum number of parallel downloads (default: 5)
- `:timeout` - Maximum time in seconds per request (default: 10)
- `:parser` - Function to parse response bodies (default: `json-parse-buffer`). Set to `nil` for raw text

**Returns:** Immediately (non-blocking). Results are delivered via callback.

## Performance

The library uses `url-retrieve` with controlled concurrency to avoid overwhelming servers or network connections. Default settings (5 concurrent requests) work well for most APIs.

For fast, reliable APIs, you can increase concurrency:

```el
:max-concurrent 10  ; or higher
```

For rate-limited APIs, decrease concurrency:

```el
:max-concurrent 2
```

## License

Copyright (C) 2025 Andros Fenollosa

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

See LICENSE file for details.
