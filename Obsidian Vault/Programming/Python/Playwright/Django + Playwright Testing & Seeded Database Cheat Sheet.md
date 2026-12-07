
A complete reference guide for setting up, organizing, and running isolated end-to-end browser tests with **Playwright**, **pytest-django**, and a seeded SQLite database snapshot without risking live data.

---

## 1. Project Folder Structure & Architecture

Keep shared test prerequisites in `conftest.py` and organize your actual test scenarios by feature inside `tests/`:

```text
CatBreeder/
├── breeder_project/
│   └── settings.py          # Contains DJANGO_SANDBOX database switch
├── main/
│   └── fixtures/
│       └── cats_seed.json   # Snapshot of real cat records + auth.user
├── tests/
│   ├── test_smoke.py        # Basic smoke tests (verifies login & app boot)
│   └── test_cats.py         # Feature tests (adding, searching, editing cats)
├── conftest.py              # Shared fixtures (async override, seed loader, logged_in_page)
├── .env                     # Ignored by Git (stores TEST_USERNAME / TEST_PASSWORD)
├── .gitignore               # Ignores .env, db.sqlite3.backup, db_sandbox.sqlite3
├── pyproject.toml           # Contains Ruff and pytest settings
└── requirements-dev.txt     # Dev dependencies (-r requirements.txt + test tools)
```

### How Fixtures vs. Tests Work Together
* **`conftest.py` (Fixtures):** Holds reusable prerequisites (`logged_in_page`) that many tests need before they start. You rarely edit this once set up.
* **`tests/test_*.py` (Test Functions):** Holds individual user journeys (`test_add_new_cat`, `test_search_cat`). Any test that needs an authenticated browser simply lists `logged_in_page: Page` in its function arguments—`pytest` automatically runs `logged_in_page` first and hands the signed-in tab to your test.

---

## 2. Daily Commands (Running & Recording Tests)

Make sure your virtual environment is active (`source .venv/bin/activate`) in the project root:

| Task                                    | Command                                                                                     |
| :-------------------------------------- | :------------------------------------------------------------------------------------------ |
| **Run all tests (fast, headless)**      | `pytest`                                                                                    |
| **Run tests and watch the browser**     | `pytest --headed --slowmo 500`                                                              |
| **Run a single test file**              | `pytest tests/test_cats.py`                                                                 |
| **Run a single test by name**           | `pytest -k test_add_new_cat`                                                                |
| **Debug step-by-step with Inspector**   | `PWDEBUG=1 pytest -k test_add_new_cat`                                                      |
| **Record clicks into Python test code** | `playwright codegen http://127.0.0.1:8000` *(with `runserver` running in another terminal)* |
| **Refresh seed data from live DB**      | `python manage.py dumpdata main auth.user --indent 2 > main/fixtures/cats_seed.json`        |
| **Run manual server with live DB**      | `python manage.py runserver`                                                                |
| **Run manual server with sandbox DB**   | `DJANGO_SANDBOX=1 python manage.py runserver`                                               |
| **Run a specific test and watch**       | `pytest -k test_add_cat --headed --slowmo 500`                                              |

### Resetting the Manual Sandbox Database
When testing manually in the browser (`DJANGO_SANDBOX=1`) and needing a clean slate:

```bash
rm -f db_sandbox.sqlite3
DJANGO_SANDBOX=1 python manage.py migrate
DJANGO_SANDBOX=1 python manage.py loaddata cats_seed.json
DJANGO_SANDBOX=1 python manage.py runserver
```

---

## 3. Writing Feature Tests (`tests/test_cats.py`)

### Essential Rules for Database Tests
1. **Always add `@pytest.mark.django_db(transaction=True)`:** Playwright drives a real browser thread, so `transaction=True` is required for the live server to read your seeded records.
2. **Automatic Rollback:** Any records created, edited, or deleted during a test (such as adding `"Luna"` below) are automatically rolled back when the test finishes. Your next test always starts fresh with your original seed data.
3. **Avoid `--reuse-db`:** Do not pass `--reuse-db` to `pytest` unless you intentionally want to skip reloading `cats_seed.json`.

### Complete Example: Adding a New Cat (`tests/test_cats.py`)

```python
import pytest
from playwright.sync_api import Page, expect

  
@pytest.mark.django_db(transaction=True)
def test_add_cat(live_server, logged_in_page: Page):
	# 1. Start at Home and click "Cats" in the top nav bar
	logged_in_page.get_by_role("link", name="Cats", exact=True).click()

	# 2. Expand the "+ Add New Cat" accordion header
	logged_in_page.get_by_text("Add New Cat").click()
  
	# 3. Fill out text fields (use exact=True when one label is a substring of another)
	logged_in_page.get_by_label("Name", exact=True).fill("Luna")
	logged_in_page.get_by_label("Pedigree Name").fill("Silvermist Luna")
	logged_in_page.get_by_label("SBT Number").fill("SBT 120126 001")
	logged_in_page.get_by_label("Microchip Number").fill("981020000123456")
	logged_in_page.get_by_label("Date of Birth").fill("2026-01-15")

	# 4. Select dropdown options by their visible text
	logged_in_page.get_by_label("Sex", exact=True).select_option(label="Female")
	logged_in_page.get_by_label("Breed").select_option(label="British Shorthair")
	logged_in_page.get_by_label("Colour").select_option(label="Blue")
	logged_in_page.get_by_label("Pattern").select_option(label="None")
	logged_in_page.get_by_label("Blood Group").select_option(label="A")

	# The Sire and Dam fields will not be populated when adding a new cat
	# This data becomes available when the cat has it's ancestry added.
	# logged_in_page.get_by_label("Sire").select_option(label="Brando")
	# logged_in_page.get_by_label("Dam").select_option(label="Dolly")

	logged_in_page.get_by_label("Status", exact=True).select_option(label="Active") 
	logged_in_page.get_by_label("Notes").fill("Added via automated Playwright test.")
  
	# 5. Submit the form
	logged_in_page.get_by_role("button", name="Add Cat").click()
  
	# 6. Confirm the new cat row appears in the grid
	new_row = logged_in_page.get_by_role("row", name="Luna")
	expect(new_row).to_be_visible()
	expect(new_row).to_contain_text("British Shorthair")
	expect(new_row).to_contain_text("Female")
```

### Quick Locator Cheat Sheet
| Element Type | Recommended Playwright Locator | Example |
| :--- | :--- | :--- |
| **Text / Date Input** | `get_by_label("Label Text")` | `page.get_by_label("Name", exact=True).fill("Luna")` |
| **Dropdown (`<select>`)** | `get_by_label("Label").select_option(...)` | `page.get_by_label("Sex").select_option(label="Female")` |
| **Button** | `get_by_role("button", name="Text")` | `page.get_by_role("button", name="Add Cat").click()` |
| **Navigation Link** | `get_by_role("link", name="Text")` | `page.get_by_role("link", name="Cats").click()` |
| **Table Row** | `get_by_role("row", name="Unique Text")` | `expect(page.get_by_role("row", name="Luna")).to_be_visible()` |
| **Accordion / Heading** | `get_by_text("Visible Text")` | `page.get_by_text("Add New Cat").click()` |

---

## 4. Rebuilding the Setup from Scratch

### Step 1: Install Packages & Chromium (Ubuntu)
Ensure `requirements-dev.txt` includes the top-level testing tools:

```text
# Development tooling (install on top of production deps).
-r requirements.txt
ruff>=0.9.0
pytest-playwright>=0.10.0
pytest-django>=4.14.0
python-dotenv>=1.2.4
```

Install into `.venv` along with Ubuntu's Chromium system dependencies:

```bash
source .venv/bin/activate
pip install -r requirements-dev.txt
playwright install --with-deps chromium
```

### Step 2: Back Up Live DB & Export Seed Fixture
```bash
cp db.sqlite3 db.sqlite3.backup
mkdir -p main/fixtures
python manage.py dumpdata main auth.user --indent 2 > main/fixtures/cats_seed.json
```

### Step 3: Add Sandbox Switch to `breeder_project/settings.py`
Ensure `import os` is at the top of `settings.py`, then update `DATABASES`:

```python
if os.environ.get("DJANGO_SANDBOX") == "1":
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.sqlite3",
            "NAME": BASE_DIR / "db_sandbox.sqlite3",
        }
    }
else:
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.sqlite3",
            "NAME": BASE_DIR / "db.sqlite3",
        }
    }
```

### Step 4: Configure `pyproject.toml` & `.env`
Add the pytest settings module to `pyproject.toml`:

```toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "breeder_project.settings"
```

Add test login credentials to `.env` (confirm `.env`, `db.sqlite3.backup`, and `db_sandbox.sqlite3` are listed in `.gitignore`):

```env
TEST_USERNAME=simon
TEST_PASSWORD=your_password_here
```

### Step 5: Create `conftest.py` (Project Root)
```python
import os

os.environ.setdefault("DJANGO_ALLOW_ASYNC_UNSAFE", "true")

import pytest  # noqa: E402
from django.core.management import call_command  # noqa: E402
from dotenv import load_dotenv  # noqa: E402
from playwright.sync_api import Page  # noqa: E402

load_dotenv()

@pytest.fixture
def seed_db(django_db_setup, django_db_blocker):
    """Reload the fixture snapshot for every test.

    Playwright tests use @pytest.mark.django_db(transaction=True) so the live
    server thread can see committed rows. That marker flushes the database
    between tests, which would wipe a session-scoped loaddata after the first
    test and break later ones (e.g. smoke after add_cat).
    """
    with django_db_blocker.unblock():
        call_command("loaddata", "cats_seed.json")


@pytest.fixture
def logged_in_page(live_server, page: Page) -> Page:
    page.goto(f"{live_server.url}/accounts/login/")
    page.get_by_label("Username or email").fill(os.environ["TEST_USERNAME"])
    page.get_by_label("Password").fill(os.environ["TEST_PASSWORD"])
    page.get_by_role("button", name="Sign in").click()
    page.wait_for_url(f"{live_server.url}/**")
    return page
```