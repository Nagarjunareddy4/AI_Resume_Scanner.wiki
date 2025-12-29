# Data Handling & Design Decisions

---

## Fresh Data per Scan

The application intentionally:
- Does NOT store scan history
- Clears old data before every scan

### Why?
- Avoid duplicate results
- Prevent confusing exports
- Improve UX clarity

---

## No Backend Dependency

All processing happens:
- In the browser
- Using client-side libraries
- With LocalStorage for temporary state

This ensures:
- Zero hosting cost
- Full privacy


