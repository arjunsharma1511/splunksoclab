# SOC Search Lab

Open `index.html` through GitHub Pages. Upload `index.html`, `style.css`, `app.js`, and `events.csv` together. The log dataset is the supplied CSV, copied without modification. The local sign-in accepts any nonempty username and password.

Students can read the task before sign-in, search and filter events, use the time range picker and field sidebar, inspect raw events, view statistics and a dashboard, save searches, complete seven investigation questions, and download a certificate.

The browser supports common practice searches such as:

- `index=main user=administrator action=LogonFailure`
- `src_ip=10.10.10.99 | stats count by action`
- `user=administrator | table _time user src_ip action process`
- `action=ProcessCreate | sort _time`

Search syntax is a focused subset for this lab. All data stays in the learner's browser. No external account or Splunk server is used.

The appearance follows the familiar Search & Reporting layout and login concept. Splunk names and visual references belong to Splunk. This classroom simulation is independently implemented.
