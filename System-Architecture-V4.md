Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Maintenance for an outline of why we switched frameworks from RedwoodJs to Remix, and changed to using Cloudflare D1 from various PostgreSQL DaaSes

Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Deployment for an outline of our deployment strategy.

Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Codebase-Structure-and-Significant-Features

We implemented a cron job in a separate codebase to write all future transactions, recurring and one-off, and deployed it on Cloudflare Workers. It would have been preferable to implement the cron job in the main Remix codebase but it initially proved more challenging to do so, so in the interest of time we cloned a general purpose Cloudflare Worker template.

We are continuing to use React, Jest (but now only for learn-to-bank-cron, now Vitest as of 29/10/2024), Storybook, Geist, Redux (although with a reduced reliance on it), Prisma, and Firebase Authentication.

See below for a system architecture diagram.

![Architecural Design drawio (6)](https://github.com/user-attachments/assets/ce87150c-c6d9-488f-98fc-c129fe9a0048)

Cypress is also now used for testing.

