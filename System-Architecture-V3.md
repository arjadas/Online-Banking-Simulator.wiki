Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Maintenance for an outline of why we switched frameworks from RedwoodJs to Remix, and changed to using Cloudflare D1 from various PostgreSQL DaaSes

Please see https://github.com/arjadas/Online-Banking-Simulator/wiki/Deployment for an outline of our deployment strategy.

We are continuing to use React, Jest (now Vitest as of 29/10/2024), Storybook, Geist, Redux (although with a reduced reliance on it), Prisma, and Firebase Authentication.

Since we switched to using Cloudflare D1, we can no longer use NocoDB for an admin console, since it's not compatible. This didn't bother us too much, since it presented the opportunity to have a consistent UI appearance through using Geist components on the admin console. We created a clone of our current codebase and located it in a subfolder to then changed it into an admin console to save time.

See below for a system architecture diagram.

![Architecural Design drawio (5)](https://github.com/user-attachments/assets/082c3a9e-4aa8-4e9d-8c8d-f80d5a264abb)


