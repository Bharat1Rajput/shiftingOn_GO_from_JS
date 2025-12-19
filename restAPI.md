#### I know you know JS but struggled in GO ok no worries , i gotch you
---

# 🧩 STEP 0 — What this codebase actually is

### Express Mental Model

```js
app.js
routes/
controllers/
middleware/
```

### Go Codebase Mental Model

```
main.go        → app.js
handlers/      → controllers
middleware/    → middleware
```

📌 Go does **not** have a framework by default.  
You are building the backend using **standard library only**.

---

# 🧩 STEP 1 — Server Entry Point

## 📄 `main.go`

### Express

```js
const express = require("express");
const app = express();

app.listen(8080);
```

---

### Go

```go
func main() {
    mux := http.NewServeMux()
    log.Fatal(http.ListenAndServe(":8080", handler))
}
```

### Explanation (JS mapping)

|Concept|Express|Go|
|---|---|---|
|App instance|`express()`|`http.NewServeMux()`|
|Start server|`app.listen()`|`http.ListenAndServe()`|

📌 `mux` = router  
📌 No global `app` object

---

# 🧩 STEP 2 — Router (VERY IMPORTANT)

### Express

```js
app.get("/health", healthHandler);
app.get("/users", usersHandler);
```

---

### Go

```go
mux.HandleFunc("/health", handlers.Health)
mux.HandleFunc("/users", handlers.Users)
```

### Translation

> “When `/users` is hit, call `Users()` function”

📌 Go routes are **function references**, not callbacks with magic context.

---

# 🧩 STEP 3 — Middleware (Logger)

### Express

```js
app.use((req, res, next) => {
  console.log(req.method, req.url);
  next();
});
```

---

### Go

```go
handler := middleware.Logger(mux)
```

### What actually happens

```
Request
 ↓
Logger middleware
 ↓
mux (router)
 ↓
handler function
```

📌 Go middleware **wraps** handlers  
📌 Express middleware **chains** handlers

---

# 🧩 STEP 4 — Health Handler (Simple One)

## 📄 `handlers/health.go`

### Express

```js
app.get("/health", (req, res) => {
  res.json({ status: "OK" });
});
```

---

### Go

```go
func Health(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{
        "status": "OK",
    })
}
```

---

### Every Word Explained

|Go|Express Equivalent|
|---|---|
|`func Health`|`(req, res) => {}`|
|`w`|`res`|
|`r`|`req`|
|`Header().Set`|`res.set()`|
|`Encode()`|`res.json()`|

📌 Go does **not auto-convert** objects to JSON.

---

# 🧩 STEP 5 — Users Handler (MAIN LOGIC)

## 📄 `handlers/users.go`

---

## 🧠 Data Definition

### Express

```js
const users = [
  { id: 1, name: "Bharat" }
];
```

---

### Go

```go
type User struct {
    ID    int
    Name  string
    Email string
}

var users = []User{ ... }
```

|JS|Go|
|---|---|
|Object|Struct|
|Array|Slice|

📌 Struct = fixed schema (safer)

---

## 🧠 Users Handler

### Express

```js
app.get("/users", (req, res) => {
  res.json(users);
});
```

---

### Go

```go
func Users(w http.ResponseWriter, r *http.Request) {

    switch r.Method {

    case http.MethodGet:
        json.NewEncoder(w).Encode(users)

    default:
        w.WriteHeader(http.StatusMethodNotAllowed)
    }
}
```

---

### Line-by-Line Translation

#### `switch r.Method`

```js
if (req.method === "GET") {}
```

---

#### `http.MethodGet`

```js
"GET"
```

📌 Constant → no typos

---

#### `Encode(users)`

```js
res.json(users)
```

---

#### `WriteHeader(405)`

```js
res.status(405)
```

📌 Status must be written **before body**

---

# 🧩 STEP 6 — Middleware Internals

## 📄 `middleware/logger.go`

### Express

```js
(req, res, next) => {
  console.log(req.method, req.url);
  next();
}
```

---

### Go

```go
func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        next.ServeHTTP(w, r)
    })
}
```

---

### Mental Model

|Express|Go|
|---|---|
|`next()`|`next.ServeHTTP()`|
|middleware chain|handler wrapping|

📌 This is **functional composition**

---

# 🧩 STEP 7 — Complete Request Lifecycle

```
Browser → :8080/users
 ↓
Logger middleware
 ↓
Router (mux)
 ↓
Users handler
 ↓
JSON response
```

Exactly same as Express.

---

# 🧠 Why Go Feels Hard Initially

|Express|Go|
|---|---|
|Implicit|Explicit|
|Magic|Manual|
|Flexible|Strict|
|Faster dev|Faster runtime|

📌 Once you understand **explicit flow**, Go becomes EASY.

---


```
// =============================
// File: main.go
// A minimal but real-world Go REST API codebase
// =============================
package main

import (
    "log"
    "net/http"

    "example.com/app/handlers"
    "example.com/app/middleware"
)

func main() {
    mux := http.NewServeMux()

    // Routes
    mux.HandleFunc("/health", handlers.Health)
    mux.HandleFunc("/users", handlers.Users)

    // Wrap router with middleware
    handler := middleware.Logger(mux)

    log.Println("Server running on :8080")
    log.Fatal(http.ListenAndServe(":8080", handler))
}

// =============================
// File: handlers/health.go
// =============================
package handlers

import (
    "encoding/json"
    "net/http"
)

func Health(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{
        "status": "OK",
    })
}

// =============================
// File: handlers/users.go
// =============================
package handlers

import (
    "encoding/json"
    "net/http"
)

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

var users = []User{
    {ID: 1, Name: "Amit", Email: "amit@test.com"},
    {ID: 2, Name: "Rahul", Email: "rahul@test.com"},
}

func Users(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    switch r.Method {
    case http.MethodGet:
        json.NewEncoder(w).Encode(users)
    default:
        w.WriteHeader(http.StatusMethodNotAllowed)
    }
}

// =============================
// File: middleware/logger.go
// =============================
package middleware

import (
    "log"
    "net/http"
    "time"
)

func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

// =============================
// Project Structure
// =============================
// app/
// ├── main.go              -> entry point (like server.js)
// ├── handlers/            -> controllers (business logic)
// │   ├── health.go
// │   └── users.go
// └── middleware/          -> middleware (like Express middleware)
//     └── logger.go
```