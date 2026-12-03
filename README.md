# 🛒 Multi-Threaded Client–Server E-Commerce System (C)

A command-line e-commerce simulation written in **C**. It uses **TCP/IP sockets** and a **multi-threaded server**, so several customers can connect, browse and shop at the same time.

## Features
- **Socket programming:** TCP communication over Winsock2 (port `9090`)
- **Multi-threading:** the server starts a separate thread (`CreateThread`) for each connected client, so customers don't block each other
- **Inventory management:** stock is tracked per size (S / M / L) and decreases automatically on purchase
- **Shopping cart:** add items, remove items and clear the cart
- **Search:** keyword-based product search
- **Filter & sort:** filter by price range and sort by price with **Bubble Sort**
- **In-memory storage:** all data lives on the server while it runs

## Architecture
```
┌──────────┐   TCP :9090   ┌───────────────────────────┐
│ Client 1 │ ────────────▶ │  Server                   │
├──────────┤               │  ├─ thread per client     │
│ Client 2 │ ────────────▶ │  ├─ product catalog/stock │
├──────────┤               │  └─ carts                 │
│ Client N │ ────────────▶ │                           │
└──────────┘               └───────────────────────────┘
```

## Build & run (Windows)
The project uses Windows APIs (Winsock2), so build it on Windows with MinGW GCC or Visual Studio.

```bash
# Build
gcc server.c -o server -lws2_32
gcc client.c -o client -lws2_32

# Run: start the server first, then one or more clients in separate terminals
server.exe
client.exe
```

## Tech
C · Winsock2 · Windows API (threads) · TCP/IP
