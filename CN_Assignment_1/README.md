# Computer Networks — Assignment 1 (IST, DS-02)

C++17 network programming lab implementations, multi-user chat system, bonus resilience test script, and execution output report based on the **Network Programming in C++ Lab Manual**.

- **Course:** Computer Networks
- **Institution / Section:** Institute of Space Technology (IST), Section DS-02
- **Group Members:** Eman Ishtiaq (251201003), Nabiha Fatima (251201006), Fareeha Rehan (251201011), Maryam Ejaz (251201036), Hifsa Eman (251201042)
- **Instructor:** Sir Faran

## Repository Contents

- **`netlab/`** — C++17 source files (`.cpp`), portable socket header (`net.hpp`), static web directory (`www/`), and `crash_test.py`
  - **Tutorial 1:** `hello.cpp`, `daytime_server.cpp` (port `1313`)
  - **Tutorial 2:** `daytime_client.cpp`
  - **Tutorial 3:** `net.hpp`, `daytime_server2.cpp`, `daytime_client2.cpp`
  - **Tutorial 4:** `echo_server.cpp`, `echo_client.cpp` (port `5000`)
  - **Tutorial 5:** `web_server.cpp` (port `8080`, serving `www/`)
  - **Tutorial 6:** `frame_server.cpp`, `frame_client.cpp` (port `5001`)
  - **Tutorial 7:** `echo_mt_server.cpp` (port `5002`)
  - **Tutorial 8:** `web_mt_server.cpp` (port `8080`, serving `www/`)
  - **Multi-user Chat System:** `chat_server.cpp`, `chat_client.cpp` (port `6000`)
  - **Bonus Task:** `crash_test.py` (tested against the web server on `127.0.0.1:8080`)
- **`CN_Assignment-1.pdf`** — Compilation, execution, and test output screenshots/report across all completed tutorials, the chat system, and the bonus test

## Build & Run (Windows — MSVC / Developer Command Prompt)

Built in the **Visual Studio 2026 Developer Command Prompt** with C++17 and exception handling (`/std:c++17 /EHsc`), then tested using `ncat` and `curl.exe` in Windows PowerShell alongside custom C++ clients and a web browser:

```bat
cl /std:c++17 /EHsc hello.cpp
cl /std:c++17 /EHsc daytime_server.cpp
cl /std:c++17 /EHsc daytime_client.cpp
cl /std:c++17 /EHsc daytime_server2.cpp
cl /std:c++17 /EHsc daytime_client2.cpp
cl /std:c++17 /EHsc echo_server.cpp
cl /std:c++17 /EHsc echo_client.cpp
cl /std:c++17 /EHsc web_server.cpp
cl /std:c++17 /EHsc frame_server.cpp
cl /std:c++17 /EHsc frame_client.cpp
cl /std:c++17 /EHsc echo_mt_server.cpp
cl /std:c++17 /EHsc web_mt_server.cpp
cl /std:c++17 /EHsc chat_server.cpp
cl /std:c++17 /EHsc chat_client.cpp

## Example Run Commands
Daytime & Portable Layer (1313): daytime_server.exe / daytime_server2.exe with daytime_client.exe / daytime_client2.exe or ncat 127.0.0.1 1313

Echo (5000 / 5002): echo_server.exe 5000 / echo_mt_server.exe 5002 with echo_client.exe 127.0.0.1 <port> or ncat

Web Server (8080): web_server.exe 8080 www / web_mt_server.exe 8080 www tested via browser, curl.exe, and ncat

Message Framing (5001): frame_server.exe 5001 and frame_client.exe 127.0.0.1 5001 one two three

Multi-user Chat (6000): chat_server.exe 6000 with multiple chat_client.exe 127.0.0.1 6000 instances and ncat

## Bonus Test: python crash_test.py web

## What Was Tested & Verified
Tutorials 1–3: IPv4/localhost daytime responses, connection refusal when server is stopped, and net.hpp RAII/Winsock wrapper behavior.

Tutorials 4–8: Line echoing, single-client and multi-client echo_client sessions, HTTP 200/400/404/405 responses, HEAD requests, path-traversal blocking (.. and %2e%2e), length-prefixed framing (ONE, TWO, THREE), and concurrent web requests.

## Multi-user Chat System (R1–R11): Multiple concurrent clients (user1, user2, user3, ...), /nick updates, duplicate/invalid nickname error handling, /who, /quit, join/leave broadcasts, incoming messages while typing, and split-packet (printf 'Hel'; sleep 2; printf 'lo\n') testing via ncat.

## Bonus Task: Tested abrupt partial HTTP connections and a 16,384-byte oversized header payload against web_server.exe; the server returned 400 Bad Request and remained healthy (200 OK on follow-up).