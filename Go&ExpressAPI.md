# Express API vs Go API — Side by Side (0 → 1)

This document shows the **same API** written in **Express (Node.js)** and **Go**, with matching folder structure and responsibilities.

---

## 1️⃣ Folder Structure (Mental Mapping)

### Express (Node.js)

```
express-app/
├── server.js          // entry point
├── routes/
│   └── user.routes.js // routing layer
├── controllers/
│   └── user.controller.js // handlers / business logic
└── middleware/
    └── logger.js      // middleware
```

### Go

```
go-app/
├── main.go            // entry point
├── handlers/
│   └── users.go       // handlers / business logic
└── middleware/
    └── logger.go      // middleware
```

🧠 **Key idea**: Different syntax, same architecture.

---

## 2️⃣ Server Entry Point

### Express — `server.js`

```js
const express = require("express");
const logger = require("./middleware/logger");
const userRoutes = require("./routes/user.routes");

const app = express();

app.use(express.json());
app.use(logger);

app.use("/users", userRoutes);

app.listen(8080, () => {
  console.log("Server running on port 8080");
});
```

### Go — `main.go`

```go
package main

import (
    "log"
    "net/http"

    "example.com/app/handlers"
    "example.com/app/middleware"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("/users", handlers.Users)

    handler := middleware.Logger(mux)

    log.Println("Server running on :8080")
    log.Fatal(http.ListenAndServe(":8080", handler))
}
```

### 🔁 Mapping

|Express|Go|
|---|---|
|`express()`|`http.NewServeMux()`|
|`app.use()`|middleware wrapping|
|`app.listen()`|`http.ListenAndServe()`|

---

## 3️⃣ Middleware (Logger)

### Express — `middleware/logger.js`

```js
module.exports = (req, res, next) => {
  console.log(req.method, req.url);
  next();
};
```

### Go — `middleware/logger.go`

```go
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
```

### 🔁 Mapping

|Express|Go|
|---|---|
|`(req, res, next)`|`(w, r)`|
|`next()`|`next.ServeHTTP()`|
|middleware chain|handler wrapping|

---

## 4️⃣ Route Layer

### Express — `routes/user.routes.js`

```js
const express = require("express");
const router = express.Router();
const { getUsers } = require("../controllers/user.controller");

router.get("/", getUsers);

module.exports = router;
```

### Go — Routing in `main.go`

```go
mux.HandleFunc("/users", handlers.Users)
```

🧠 Go does not separate routes by method automatically.

---

## 5️⃣ Handler / Controller Logic

### Express — `controllers/user.controller.js`

```js
const users = [
  { id: 1, name: "Amit", email: "amit@test.com" },
  { id: 2, name: "Rahul", email: "rahul@test.com" }
];

exports.getUsers = (req, res) => {
  res.json(users);
};
```

### Go — `handlers/users.go`

```go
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

    if r.Method == http.MethodGet {
        json.NewEncoder(w).Encode(users)
        return
    }

    w.WriteHeader(http.StatusMethodNotAllowed)
}
```

### 🔁 Mapping (MOST IMPORTANT)

|Express|Go|
|---|---|
|`req`|`*http.Request`|
|`res`|`http.ResponseWriter`|
|`res.json()`|`json.NewEncoder(w).Encode()`|
|`req.method`|`r.Method`|

---

## 6️⃣ Full Request Flow (Same in Both)

```
Client → Middleware → Router → Handler → Response
```

Express hides steps.  
Go makes every step explicit.

---

## 7️⃣ One-Line Mental Model (Remember This)

> **Express = convenience & magic**  
> **Go = explicit control & performance**

Same backend thinking. Different syntax.

---
	