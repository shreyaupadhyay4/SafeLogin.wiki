SAFELOGIN: SECURE LOGIN API (2-WEEK PLAN)

WHAT IT DOES
A backend where users sign up and log in, and the system defends itself against password guessing.
- /signup: creates account, password stored HASHED
- /login: checks password, returns JWT token
- Lockout: 5 wrong passwords in 5 minutes locks the account
- /me: works only with a valid token
- /failed-logins: lists recent failed attempts

TECH STACK
Python, FastAPI, SQLite, SQLAlchemy, passlib (bcrypt), python-jose

TOOLS TO INSTALL
Python 3.10+, VS Code, Git + GitHub account, Postman, DB Browser for SQLite

SETUP COMMANDS
mkdir safelogin && cd safelogin
python3 -m venv venv
source venv/bin/activate        (Windows: venv\Scripts\activate)
pip install fastapi uvicorn sqlalchemy passlib bcrypt python-jose
pip freeze > requirements.txt
git init
Run app: uvicorn main:app --reload   -> open http://localhost:8000/docs

FOLDER STRUCTURE
safelogin/
  venv/
  main.py          (app + all routes)
  database.py      (DB connection, get_db)
  models.py        (User, LoginAttempt tables)
  schemas.py       (request shapes)
  auth.py          (hash, verify, token functions)
  attack_test.py   (tests your own lockout)
  requirements.txt
  .gitignore       (venv/, *.db, __pycache__/, .env)
  README.md

BUILD PARTS
1. Skeleton (main.py): FastAPI app with one "/" route. Test: /docs opens.
2. Database (database.py, models.py): engine, SessionLocal, Base, get_db().
   User(id, email unique, hashed_password)
   LoginAttempt(id, email, ip, success, timestamp)
   Test: DB file has 2 tables.
3. Schemas: UserCreate(email, password), Token(access_token, token_type).
4. Auth helpers (auth.py): hash_password, verify_password,
   create_token (sub=email, exp=now+60min), get_email_from_token.
5. /signup: reject duplicate email (400), hash password, save user.
   Test: DB shows a hash, not the real password.
6. /login: get IP -> count failures for this email in last 5 min ->
   if 5 or more return 403 -> verify password -> save LoginAttempt ->
   wrong = 401 (same message for bad email or bad password) -> right = token.
   Test: 6 wrong tries, then correct password still locked.
7. /me: read "Authorization: Bearer <token>", verify, return email. No token = 401.
8. /failed-logins: newest 50 rows where success == False. Protect it later.
9. attack_test.py: 7 wrong passwords then the right one, print status codes.
   Expected: 401 x5, then 403, 403, then 403 even for the correct password.
10. README + GitHub push: summary, flow, security features, run steps, screenshot.

WEEK 1: FOUNDATION AND ACCOUNTS
Day 1: Video #3. Install tools. Part 1.
Day 2: FastAPI tutorial (First Steps, Path/Query params). Practice routes.
Day 3: FastAPI SQL Databases tutorial. Part 2.
Day 4: Video #7 (Serialization). Part 3.
Day 5: Video #8 first half (hashing). Part 4 hash/verify.
Day 6: Video #9 (Validations). Part 5 /signup.
Day 7: Git basics. Commit and push. Review.

WEEK 2: LOGIN, DEFENSE, MONITORING
Day 8: Video #8 second half (JWT), jwt.io. Token functions.
Day 9: FastAPI Security docs. Part 6 login (no lockout yet).
Day 10: Plan the 5-minute counting logic on paper. Add lockout.
Day 11: FastAPI Depends + headers. Part 7 /me.
Day 12: OWASP Authentication Cheat Sheet. Part 8 /failed-logins.
Day 13: requests library basics. Part 9 attack script.
Day 14: Part 10 README and final push.

VIDEOS (Sriniously playlist): #3, #7, #8, #9 only

COMMON FIXES
- ModuleNotFoundError: venv not active
- bcrypt error with passlib: pip install bcrypt==4.0.1
- SQLite thread error: connect_args={"check_same_thread": False}
- Lockout never triggers: save a LoginAttempt row every time, compare in UTC
- Token rejected: check "Bearer <token>" format and same secret/algorithm

FINISH CHECKLIST
[ ] Passwords hashed   [ ] Token expires   [ ] 5 fails = locked
[ ] /me needs token    [ ] /failed-logins works
[ ] Attack script proves lockout   [ ] README + GitHub done

RESOURCES
fastapi.tiangolo.com/tutorial | docs.sqlalchemy.org | jwt.io
cheatsheetseries.owasp.org | automatetheboringstuff.com

NEXT (after finishing): rate limiter, request logger, auto IP