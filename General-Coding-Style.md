- Naming Conventions:

  - Use camelCase for variables, functions, and object properties.
    - `let userName = "JohnDoe";`
    - `function calculateTotalAmount() { ... }`

  - File names should be in camelCase for routes.
    - `paySomeone.tsx`

  - File names should be in PascalCase for components.
    - `AcountCard.tsx`

- Comments and Documentation:
  - Use `//` for single-line comments and `/* ... */` for multi-line comments.

- Code Formatting:
  - Use 2 spaces for indentation.
  - Always include a space after keywords like `if`, `for`, `while`.
  - Use single quotes for strings, unless a string contains a single quote that would need escaping.
  - For defining a component (except providers), use a const and an arrow:
  - Use `const `instead of `let `or `var `where possible.

`const Component: React.FC<ComponentProps> = ({ accounts, userPrevContact, onBack, actionData }) => {`

`export default Component;`
  - For defining a route component, use a function:
`export default function Route() {`

The file name of the route (which determines the URL) can be decoupled from the name of the route's React component.
- All actions and loaders must be defined as so:

`export const loader: LoaderFunction = async ({ context, request }: { context: any, request: Request }) => {`

`export const action: ActionFunction = async ({ context, request }: { context: any, request: Request }) => {`
(may or may not include context and request depending on their use)
