Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Maintenance for an outline of why we switched frameworks from RedwoodJs to Remix.

Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Deployment for an outline of our deployment strategy.

We are continuing to use React, Jest, Storybook, Geist, Redux (although with a reduced reliance on it), Prisma, and Firebase Authentication. We decided to abandon using Docker, because by switching to an SSR app on Edge functions, it's more difficult to containerize but there is also a reduced need to containerize. There is a reduced need to containerize also because we are just a small team that can develop in production since no one is relying on our app (yet), and we are using a DaaS which also cannot be simulated in a container easily. Specifically, we can develop on the production database, although both Neon and Xata support database branching for the purpose of not developing in production We can use this for a more acceptable imitation of CI/CD, and allow for all team members to not have to spin up their own local database for development, contributing to significant time-saving gains due to the fact that most team members are new to the technologies, like PostgreSQL, being used.

We decided to use a relational database because we believed a table structure would be best suited for a (simulated) banking system. We figured most existing banking systems use relational databases, so we believed it would be beneficial to gain experience developing a FinTech app with the conventional database pattern. We chose PostgreSQL, and this was mainly because we wanted a serverless/DaaS relational database, and most of these use PostgreSQL. However, we have also found PostgreSQL's extra features (particularly the expanded possibilities of data types) to be quite beneficial.

We are still planning to use NocoDB for an admin dashboard, although if it doesn't provide us with the customizability we desire we may use an admin console template from Vercel. We may deploy this on either Vercel (for integration with the template), Cloudflare (for consistency with the Remix app deployment) or Firebase App Hosting (for its ability to host long-running Next.js or Angular apps with generous limits).

See below for a system architecture diagram. As you can see, it is much more simple and less elaborate than the old RedwoodJs system architecture diagram.

![Architecural Design drawio (2)](https://github.com/user-attachments/assets/a06152b9-1f91-42c0-a835-cb6fc3cef884)


