
# 📘 Calculator App Tutorial — Python Backend + Frontend UI

## System Architecture (Logical)

```mermaid
graph TB
    %% Client Layer
    subgraph "Client Applications"
        WebApp[Web Calculator App]
        DesktopApp[Desktop Calculator App]
    end

    %% Application Layer
    subgraph "Calculator API Service"
        CalculatorAPI[Calculator API Server<br/>Python Flask/FastAPI]
    end

    %% Data Sources
    subgraph "External Data Sources"
        MathAPI[Mathematical Constants API<br/>π, e, Golden Ratio]
        ForexAPI[Currency Exchange API<br/>Real-time Rates]
        StockAPI[Financial Data API<br/>Stock Prices]
    end

    %% Internal Storage
    subgraph "Simple Storage"
        LocalDB[(SQLite Database<br/>Calculation History)]
    end

    %% Connections
    WebApp --> CalculatorAPI
    DesktopApp --> CalculatorAPI
    
    CalculatorAPI --> MathAPI
    CalculatorAPI --> ForexAPI
    CalculatorAPI --> StockAPI
    CalculatorAPI --> LocalDB

    %% Styling
    classDef clientStyle fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef apiStyle fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef dataStyle fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef storageStyle fill:#fce4ec,stroke:#880e4f,stroke-width:2px

    class WebApp,DesktopApp clientStyle
    class CalculatorAPI apiStyle
    class MathAPI,ForexAPI,StockAPI dataStyle
    class LocalDB storageStyle
```


---

## Step 1 —  Python Backend

 **Prompt:**

```
Create a Python Flask backend for a Calculator API Service:
- Endpoints:
  - /calculate (POST: expression → result)
  - /constants (GET: return π, e, golden ratio from Math API)
  - /forex (GET: currency exchange rates via Forex API)
  - /stocks (GET: stock price lookup via Stock API)
  - /history (GET: fetch stored calculations from SQLite)
- SQLite integration: save each calculation request+result with timestamp.
- Error handling: invalid expressions, API failures, DB errors.
- Structure code into app.py (routes), models.py (history schema), services/ (external API clients).
- Requirements: flask, requests, sqlite3.
Do not add Node.js or JavaScript; backend only.
```

---

## Step 2 — Implement External API Clients

 **Prompt:**

```
In services/, implement three Python clients:
1. math_service.py: fetch mathematical constants (π, e, golden ratio) from a mock endpoint; fallback to hardcoded if API unavailable.
2. forex_service.py: fetch real-time currency exchange rates (mock or external API).
3. stock_service.py: fetch stock prices (mock or external API).
Add retry and timeout logic with requests; return structured dicts {value, source, timestamp}.
```

---

## Step 3 — Database Model for History

 **Prompt:**

```
In models.py, create a SQLite schema for calculation history:
- Table: calculations (id, expression, result, timestamp)
- Functions: init_db(), add_calculation(expression, result), get_all_calculations(limit=20)
Use sqlite3 with safe parameterized queries. Ensure init_db runs automatically on startup.
```

---

## Step 4 — Build Web Frontend (UI)

 **Prompt:**

```
Create a web calculator UI with:
- index.html: 
  - Calculator layout (buttons for digits, operators, clear, equals).
  - A history panel showing last 10 calculations.
  - Buttons for "π", "e", "golden ratio", "forex rates", "stock prices".
- styles.css:
  - Professional blue theme; responsive design with flexbox/grid.
  - Clear button styles for primary, secondary, disabled.
- app.js:
  - Handle button clicks, build expressions, call /calculate API.
  - Display results and append to history panel.
  - Fetch constants, forex, and stock data from backend.
  - Error handling: invalid inputs, network failures.
```

---

## Step 5 — Add Desktop Client

 **Prompt:**

```
Create a Python desktop calculator using Tkinter:
- UI: Entry field for expression, buttons for digits/operators, output label.
- Buttons to fetch constants, forex rates, stock prices (call backend endpoints).
- History view with last 10 calculations.
- Error handling for invalid expressions and offline mode.
Keep styling simple but functional.
```

---

## Step 6 — Production Enhancements

 **Prompt:**

```
Enhance backend and frontend for production readiness:
- Backend:
  - Add CORS support for frontend.
  - Add logging (info, error).
  - Add config.py for API keys, DB path.
- Frontend:
  - Show loading spinners when calling backend.
  - Graceful degradation: fallback to local calculation if API unreachable.
  - Persist recent history in localStorage as a backup.
- Security:
  - Sanitize input expressions (no eval injection).
  - Use safe math parsing (e.g., sympy or ast).
```

---

## Step 7 — Run & Test

 **Prompt:**

```
Write detailed instructions for testing:
- Start backend with flask run.
- Open frontend index.html in browser, connect to backend.
- Try calculations: 2+2, (3*π)+e, currency conversion, stock lookup.
- Verify history stored in SQLite.
- Test desktop client with python calculator.py.
- Edge cases: invalid inputs, API downtime, DB unavailability.
```

---

## Step 8 — Final QA Checklist

 **Prompt:**

```
Generate a QA checklist for this Calculator system:
- Backend: all endpoints reachable; error codes/logging consistent.
- Frontend: buttons functional; responsive design; error messages clear.
- Desktop: works cross-platform; handles backend offline gracefully.
- Data: history persists in SQLite; localStorage fallback works.
- Security: no code injection; input sanitized.
- Performance: responses <500ms; API retries limited.
- Accessibility: ARIA roles for frontend; keyboard usable.
```

---

✅ By following these steps, learners will produce a **multi-layered calculator system**:

* **Python backend** with APIs + SQLite
* **Web frontend** in HTML/JS/CSS
* **Desktop frontend** in Tkinter
* Integration with **external APIs** (mock/real)

---

Do you want me to **merge this into the same format** as your chatbot tutorial (with numbered headings like *Overview → Features → Usage*) so that both instruction sets look identical for your students?
