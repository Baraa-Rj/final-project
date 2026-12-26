# Human Rights Case Management

**A React screen for recording and reviewing human rights cases.** It lists cases, opens the details of each one and adds new ones through a form.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

The whole interface is one component, [`CaseManagementUI.jsx`](CaseManagementUI.jsx):

- a table of cases, with loading and error states
- a window that shows one case in full
- a form to add a case

It talks to a REST API at `http://localhost:8000`:

| Request | Purpose |
|---|---|
| `GET /cases` | Load every case |
| `POST /cases` | Save a new one |

## Use it

The repository holds the component, not a full application. To try it, copy `CaseManagementUI.jsx` into a React project that uses Tailwind CSS, install its two dependencies and start an API with the two routes above.

```bash
npm install axios lucide-react
```

The API that belonged to this project is not included.
