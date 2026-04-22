# General Rules

## Case
- Files should be named in **PascalCase** unless specified otherwise.
- Variables and functions must use **camelCase**.

---

## File Headers
- Include your name in the header of every file you modify as authorship validation.

---

## Functions
- Static functions must not include the `public` keyword.

---

## Typing
- Type all functions (parameters and return type).
- Type all domain-related code (interfaces, DTOs, API contracts).
- Do not type local variables if TypeScript can infer their type.
- Reusable types must be defined in the `src/types` directory.

---

## Imports
- External imports go first.
- Internal imports go after external imports.
- Add a comment before each block to indicate whether they are external or internal.
- Organize imports alphabetically.

---

## Exports
- Do not use the `default` keyword in exports.

---

## Routes
- Associate a view with each route.
- Do not include logic inside the routes file.
- Maintain a consistent structure across all routes.

---

## Seeders
- Seeder files must be named using **camelCase**.

---

## Services
- Use services as a bridge between the store and the view.
- Use DTOs to update the store when creating or modifying records.

---

## Stores
- Use **Pinia** for state management.
- Store data in local storage.

---

## Views
- Each view must be a **Single File Component (SFC)**.
- File structure must follow: `script → template → style`.
- Comment each section inside the `<script>` tag.

### Script section order:
1. External libraries  
2. Internal libraries  
3. Props  
4. Emits  
5. Non-reactive variables  
6. Reactive variables  
7. Selectors  
8. Functions  
9. Watchers  

---

## Components
- All component files must include the suffix `Component`.

### Additional rules:
- Do not define reusable code inside views; use utilities instead.
- Do not call a store directly from a view.
- Use the layout defined in `App.vue`, except for views that don't require it.
- Watcher parameters must use the prefix `old` and `new` + variable name (camelCase).
