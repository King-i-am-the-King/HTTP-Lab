# HTTP Lab (C++)

An educational C++ project exploring HTTP/1.1 request formatting, TCP socket programming, and basic networking concepts.

## Overview

HTTP Lab is designed to help developers understand how HTTP requests are structured and how TCP connections work.

The project explores:

- HTTP/1.1 request formatting
- POST request headers
- Content-Length
- Random payload generation
- IPv4 address parsing
- TCP socket fundamentals
- Connection handling
- Basic input validation

## Purpose

This project is intended for educational use and controlled testing on localhost or systems where explicit permission has been granted.

It is not intended for denial-of-service attacks, service disruption, or unauthorized network traffic.

## Requirements

- C++17 or newer
- Windows with Winsock support for the current implementation
- A C++ compiler such as MSVC

## Building

Open the project in Visual Studio and build using the C++17 standard.

The current implementation uses the Winsock library (`ws2_32`).

## HTTP Concepts

### HTTP POST

The project explores the structure of an HTTP POST request, including:

- Request method
- Request target
- HTTP version
- Host header
- Content-Length
- Message body

### TCP

TCP provides a reliable, connection-oriented transport layer for communication between applications.

HTTP/1.1 commonly uses TCP as its transport.

## Safety

Use this project only in a controlled environment.

- Keep testing restricted to localhost by default.
- Do not send repeated requests to third-party systems.
- Obtain authorization before testing systems you do not own.
- Avoid configurations that could disrupt services.

## Current Limitations

This is an experimental learning project.

Known limitations include:

- Windows-specific socket implementation
- Limited input validation
- Incomplete handling of partial sends
- No HTTPS/TLS implementation
- Limited HTTP response parsing

## License

MIT License — see [LICENSE](LICENSE).

## Disclaimer

This project is provided for educational purposes. Users are responsible for ensuring that their testing complies with applicable laws and the terms of service of any systems they use.
