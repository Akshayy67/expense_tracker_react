<div align="center">

# Expense Tracker

**Log expenses, filter them by category and see the total update as you go.**

A small React + TypeScript app built around a schema-validated form.

<br/>

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?style=for-the-badge&logo=vite&logoColor=white)
<br/>
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-7-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-4-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

---

## What it does

- **Add an expense** with a description, an amount and a category.
- **Validates every field before it saves.** The rules are:
  - the description must be 3 to 50 characters;
  - the amount must be between 0.01 and 100,000;
  - the category must come from the list.

  Errors show under the field, and the form clears after a successful submit.
- **Lists expenses in a table** with a Delete button on each row.
- **Filters by category** (Groceries, Utilities, Entertainment) or shows all categories.
- **Totals the visible rows** in the table footer, to two decimal places.

> Expenses are kept in React state, so a page refresh resets the list to its sample rows.

## Built with

| Concern | Tech |
| --- | --- |
| UI | React 18 with function components and hooks |
| Language | TypeScript (strict mode) |
| Forms | react-hook-form 7 with `@hookform/resolvers` |
| Validation | Zod 4 schema, with the form type inferred via `z.infer` |
| Styling | Bootstrap 5 (`form-control`, `form-select`, `table`) |
| Tooling | Vite 4 with `@vitejs/plugin-react` |

## Run it locally

Requires Node.js and npm.

```bash
git clone https://github.com/Akshayy67/expense_tracker_react.git
cd expense_tracker_react
npm install
npm run dev
```

Vite prints a local URL (usually `http://localhost:5173`). Open it in your browser.

The other scripts in `package.json` are:

| Script | Runs |
| --- | --- |
| `npm run build` | `tsc && vite build` (type-checks, then bundles) |
| `npm run preview` | `vite preview` (serves the built bundle) |

> The lockfile pins TypeScript 4.9.5, but Zod 4's type definitions use `const` type parameters, which need TypeScript 5.0 or later. If the `tsc` step in `npm run build` reports errors from `zod`, upgrade the `typescript` dev dependency to 5.x.

## How it works

- **`src/App.tsx` owns the state.** It holds the `expenses` array and the `selectedCategory` in `useState` and derives `visibleExpenses` from them. It passes `onSubmit`, `onSelectCategory` and `onDelete` callbacks down to the child components.
- **`src/expense-tracker/components/ExpenseForm.tsx` validates input.** It declares a Zod schema and infers the form's type from it, then connects the schema to `useForm` through `zodResolver`. `valueAsNumber` turns the amount input into a real number before validation.
- **`src/expense-tracker/categories.ts` defines the category list once.** It exports the list as a `const` tuple, and that single list drives the Zod `enum`, the form's dropdown and the filter in `ExpenseFilter.tsx`.
- **`src/expense-tracker/components/ExpenseList.tsx` renders the table.** It computes the footer total with `reduce`, and it renders nothing when the filtered list is empty.

## Project structure

```
src/
├── App.tsx                        # state + wiring
├── main.tsx                       # React root, imports Bootstrap CSS
└── expense-tracker/
    ├── categories.ts              # single source of truth for categories
    └── components/
        ├── ExpenseForm.tsx        # react-hook-form + Zod
        ├── ExpenseFilter.tsx      # category <select>
        └── ExpenseList.tsx        # table, delete, total
```
