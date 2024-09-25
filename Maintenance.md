# Changed framework from RedwoodJS to Remix

We decided to switch the framework from RedwoodJS to Remix to take advantage of Remix's more integrated and seamless development approach. Unlike RedwoodJS, which distinctly separates frontend and backend concerns, Remix allows both frontend and backend logic to be handled together within the same files. This unified structure simplifies the development process and enhances efficiency.

**Key Benefits of Remix:**

- Integrated Frontend and Backend Logic - Remix enables handling of both frontend and backend logic in a unified file structure, reducing complexity and improving developer productivity.

- Built-in Form Handling - Remix provides built-in support for handling forms, making it easier to manage form submissions, validation, and state management directly within the framework.

- Efficient Routing System- With its nested routing capabilities, Remix allows for a modular and organized route structure, improving the navigation and maintainability of complex applications.

- Optimized Server-Side Rendering (SSR) - Remix offers efficient server-side rendering, which improves page load times and enhances SEO. It ensures that data is fetched and rendered on the server before being sent to the client, providing a faster and more reliable user experience.

- Optimized Page Loading and Performance - The framework's optimized data loading and code splitting features ensure that only the necessary data and code are loaded for each page, resulting in faster page loads and reduced server load.

- Flexible Deployment Options - Remix supports a variety of deployment platforms, including Vercel, Netlify, and Docker, allowing for greater flexibility in choosing the best hosting environment for the project.

This decision was made to streamline the development process and leverage Remix's powerful features for building a scalable and efficient online banking simulator.

# Changed database from Neon to Xata

We switched from Neon to Xata because Neon imposes a monthly usage traffic limit on the free plan, which we exceeded during the development phase. Specifically, Neon offers only 5 GB of computing in its free tier and limits to a certain number of connections and data traffic per month.

On the other hand, Xata provides a more flexible free tier with a higher data storage limit of 15 GB and higher data traffic rate, making it a better choice for our needs 

# Updated UI by changing background colour

We updated the background theme to enhance the visual appeal of the application while ensuring that it remains bright and accessible for all users, particularly the elderly.
