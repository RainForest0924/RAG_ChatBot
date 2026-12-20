# Login Feature Specification

## Background

This project is a Streamlit-based consultation chatbot. The application must continue to start from `main.py`, so local startup remains:

```bash
streamlit run main.py
```

Deployment on Fly.io must keep using the same entry point.

## Goal

Add a login screen before users can access the existing consultation chatbot page. The login feature is for demo use only and will support one predefined admin account.

## Login Screen

When the website starts, unauthenticated users must see a login screen before the chatbot UI.

The login screen should contain only these six primary UI elements:

1. Account label
2. Password label
3. Account input field
4. Password input field
5. Password visibility toggle button beside the password input, such as an eye icon
6. Login button below the input fields

## Authentication Flow

1. User enters the account name in the account input field.
2. User enters the password in the password input field.
3. By default, the password field masks the password with `*` or Streamlit's password masking behavior.
4. When the password visibility button is pressed, the password should be shown in plain text.
5. When the login button is pressed:
   - If the account and password are correct, the app sets `st.session_state["authenticated"] = True` and shows the existing consultation chatbot page.
   - If the account or password is incorrect, the app shows an error message indicating that the account or password is incorrect.

## Failed Login Lockout

If the user enters incorrect credentials five consecutive times:

1. The login button must be disabled.
2. The disabled state must last five minutes.
3. After five minutes, the user can attempt to log in again.
4. Failed-attempt tracking should reset after a successful login.

## Demo Admin Account

The demo admin account is:

- Account: `ChatBotAdmin`
- Password: `Test123456`

The plaintext password must not be stored in code.

## Secrets Configuration

The admin credentials must be stored in `.streamlit/secrets.toml` under the current project folder.

Required secret keys:

```toml
ADMIN_USERNAME = "ChatBotAdmin"
ADMIN_PASSWORD_HASH = "<Argon2 hash of Test123456>"
```

`ADMIN_PASSWORD_HASH` must contain the Argon2 hash of `Test123456`.

Fly.io secrets will be configured manually by the project owner and do not need to be handled in this implementation.

## Session State

The application must use Streamlit session state to track authentication:

```python
st.session_state["authenticated"] = True
```

or

```python
st.session_state["authenticated"] = False
```

Unauthenticated users must remain on the login screen. Authenticated users must be allowed to access the existing chatbot UI.

## Implementation Constraints

1. `main.py` remains the application entry point.
2. The existing chatbot page should continue to work after successful login.
3. The login feature should be implemented with minimal changes to the existing chatbot logic.
4. Password verification must use Argon2 hash verification, not plaintext comparison.
5. Fly.io deployment compatibility must be preserved.

## Acceptance Criteria

1. Running `streamlit run main.py` opens the login screen first.
2. The login screen contains the required six primary UI elements.
3. Password input is hidden by default.
4. Pressing the password visibility button toggles password visibility.
5. Correct admin credentials authenticate the user and show the existing chatbot page.
6. Incorrect credentials show an account/password error message.
7. Five consecutive incorrect attempts disable the login button for five minutes.
8. After the lockout period, login attempts are allowed again.
9. Successful login sets `st.session_state["authenticated"] = True`.
10. Unauthenticated state uses `st.session_state["authenticated"] = False`.
11. Admin username and password hash are read from `.streamlit/secrets.toml`.
