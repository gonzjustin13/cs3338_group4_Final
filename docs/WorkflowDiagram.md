# Manga Library Workflow

The diagram shows the proposed web application at a high level.

```mermaid
flowchart TD
    Reader["Reader"] -->|"Opens the site"| Browser["Web UI in the browser"]
    Browser -->|"Browse, sign in, or manage saved titles"| App["Manga Library application"]

    App -->|"Reads public title information"| Catalog[("Manga catalog")]
    App -->|"Verifies sign-in using stored password hashes"| Accounts[("Reader accounts")]
    App -->|"Reads or updates the signed-in reader's lists"| Saved[("Bookmarks and Read Later")]

    App -->|"Returns the catalog, account status, or personal lists"| Browser
```

- **Browse.** Visitors can open the catalog and view title details without signing in.
- **Sign in.** The browser submits the sign-in form to the application. The application checks the account and establishes a signed-in session when the credentials are valid.
- **Manage saved titles.** The application uses the signed-in account to load, add, or remove entries in My Library. Each reader can access only their own lists.
- **Data access.** The application accesses the database records and returns the information the browser needs for the requested page. The catalog, accounts, and saved lists shown above are logical data groups that can live in one database.
