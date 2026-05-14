# Awesome Laravel Next.js Stack

> A curated list of production-ready Laravel and Next.js packages, tools, starter kits, integrations, and architecture resources for building modern full-stack applications.

Laravel is excellent for APIs, business logic, authentication, queues, events, payments, admin systems, and backend workflows. Next.js is excellent for modern React frontends, SEO-friendly pages, dashboards, app interfaces, and full-stack frontend delivery.

This list focuses on tools that help developers build real projects with Laravel as the backend and Next.js as the frontend.

## Contents

- [Starter Kits](#starter-kits)
- [Laravel Backend](#laravel-backend)
- [Next.js Frontend](#nextjs-frontend)
- [Authentication](#authentication)
- [Authorization and Roles](#authorization-and-roles)
- [API Development](#api-development)
- [Forms and Validation](#forms-and-validation)
- [Database and ORM](#database-and-orm)
- [File Uploads and Media](#file-uploads-and-media)
- [Payments and Billing](#payments-and-billing)
- [Queues and Background Jobs](#queues-and-background-jobs)
- [Notifications](#notifications)
- [Search](#search)
- [Admin Panels](#admin-panels)
- [UI and Design Systems](#ui-and-design-systems)
- [Testing](#testing)
- [Code Quality](#code-quality)
- [Security](#security)
- [DevOps and Deployment](#devops-and-deployment)
- [Monitoring and Debugging](#monitoring-and-debugging)
- [Architecture Resources](#architecture-resources)
- [Contributing](#contributing)

## Starter Kits

- [Laravel Starter Kits](https://laravel.com/starter-kits) - Official Laravel starter kits for quickly scaffolding authentication, registration, settings, and common application structure.
- [Laravel Breeze Next.js](https://github.com/laravel/breeze-next) - Next.js frontend implementation for Laravel Breeze, powered by Laravel Sanctum.
- [Next.js](https://nextjs.org/) - The React framework for building modern web applications with routing, rendering, server components, and production tooling.
- [Create Next App](https://nextjs.org/docs/app/api-reference/cli/create-next-app) - Official CLI for creating a new Next.js project.
- [Laravel Installer](https://laravel.com/docs/installation) - Official way to create new Laravel applications.
- [Laravel Sail](https://laravel.com/docs/sail) - Docker-based local development environment for Laravel projects.

## Laravel Backend

- [Laravel](https://laravel.com/) - PHP framework for building web applications, APIs, queues, events, jobs, notifications, and backend systems.
- [Laravel Sanctum](https://laravel.com/docs/sanctum) - Lightweight authentication system for SPAs, mobile apps, and token-based APIs.
- [Laravel Passport](https://laravel.com/docs/passport) - OAuth2 server implementation for Laravel applications.
- [Laravel Cashier Stripe](https://laravel.com/docs/billing) - Billing and subscription management for Stripe.
- [Laravel Cashier Paddle](https://laravel.com/docs/cashier-paddle) - Billing and subscription management for Paddle.
- [Laravel Horizon](https://laravel.com/docs/horizon) - Dashboard and configuration system for Redis queues.
- [Laravel Telescope](https://laravel.com/docs/telescope) - Debug assistant for requests, exceptions, logs, jobs, queries, mail, notifications, and more.
- [Laravel Pulse](https://laravel.com/docs/pulse) - Application performance and usage insights for Laravel.
- [Laravel Reverb](https://laravel.com/docs/reverb) - First-party WebSocket server for real-time Laravel applications.
- [Laravel Scout](https://laravel.com/docs/scout) - Driver-based full-text search for Eloquent models.
- [Laravel Socialite](https://laravel.com/docs/socialite) - OAuth authentication with services like Google, GitHub, Facebook, and others.
- [Laravel Pennant](https://laravel.com/docs/pennant) - Feature flag management for Laravel applications.
- [Laravel Octane](https://laravel.com/docs/octane) - High-performance Laravel runtime using servers like FrankenPHP, Swoole, or RoadRunner.

## Next.js Frontend

- [Next.js Docs](https://nextjs.org/docs) - Official documentation for routing, rendering, caching, data fetching, middleware, metadata, and deployment.
- [App Router](https://nextjs.org/docs/app) - Modern Next.js routing system built around layouts, server components, loading states, and nested routes.
- [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) - Next.js feature for handling server-side mutations from React components.
- [Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers) - API route functionality for the App Router.
- [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) - Middleware for request handling, redirects, rewrites, headers, and auth flows.
- [Next.js Image](https://nextjs.org/docs/app/api-reference/components/image) - Optimized image component for responsive images and performance.
- [Next.js Metadata](https://nextjs.org/docs/app/building-your-application/optimizing/metadata) - Built-in metadata and SEO handling for App Router projects.

## Authentication

- [Laravel Sanctum](https://laravel.com/docs/sanctum) - Best fit for Laravel API authentication with a Next.js SPA or frontend app.
- [NextAuth.js/Auth.js](https://authjs.dev/) - Authentication library for Next.js and modern JavaScript applications.
- [Lucia Auth](https://lucia-auth.com/) - Lightweight auth library for custom authentication flows.
- [Clerk](https://clerk.com/docs/nextjs) - Hosted authentication and user management for Next.js.
- [Laravel Socialite](https://laravel.com/docs/socialite) - OAuth authentication on the Laravel side.
- [Spatie Laravel Login Link](https://github.com/spatie/laravel-login-link) - Generate temporary login links for Laravel users.
- [Prisma Adapter for Auth.js](https://authjs.dev/getting-started/adapters/prisma) - Useful when using Auth.js with Prisma in a Next.js project.

## Authorization and Roles

- [Spatie Laravel Permission](https://github.com/spatie/laravel-permission) - Popular package for managing roles and permissions in Laravel.
- [Laravel Gates and Policies](https://laravel.com/docs/authorization) - First-party authorization system for controlling access to models and actions.
- [CASL](https://casl.js.org/) - Authorization library for JavaScript apps, useful for frontend permission checks.
- [AccessControl](https://github.com/onury/accesscontrol) - Role and attribute-based access control for Node.js and frontend logic.
- [Permit.io](https://www.permit.io/) - Authorization platform for RBAC, ABAC, and policy-based permissions.

## API Development

- [Laravel API Resources](https://laravel.com/docs/eloquent-resources) - Transform Eloquent models and collections into clean JSON responses.
- [Laravel Request Validation](https://laravel.com/docs/validation) - Backend validation for API requests and form submissions.
- [Laravel Routing](https://laravel.com/docs/routing) - Define API routes, route groups, middleware, and route model binding.
- [Laravel Middleware](https://laravel.com/docs/middleware) - Filter HTTP requests for authentication, authorization, throttling, and more.
- [Laravel Rate Limiting](https://laravel.com/docs/routing#rate-limiting) - Protect APIs from abuse using configurable request limits.
- [Dedoc Scramble](https://scramble.dedoc.co/) - Generate OpenAPI documentation for Laravel APIs.
- [Scribe](https://scribe.knuckles.wtf/) - Generate API documentation for Laravel applications.
- [OpenAPI Generator](https://openapi-generator.tech/) - Generate API clients, SDKs, and documentation from OpenAPI specs.
- [Axios](https://axios-http.com/) - HTTP client commonly used in Next.js apps.
- [Ky](https://github.com/sindresorhus/ky) - Lightweight HTTP client based on Fetch.
- [Zodios](https://www.zodios.org/) - Type-safe API client using Zod schemas.

## Forms and Validation

- [React Hook Form](https://react-hook-form.com/) - Performant form management for React and Next.js.
- [Zod](https://zod.dev/) - TypeScript-first schema validation library.
- [React Hook Form Resolvers](https://github.com/react-hook-form/resolvers) - Connect React Hook Form with Zod, Yup, Joi, Ajv, and other validation libraries.
- [Yup](https://github.com/jquense/yup) - JavaScript schema validation library.
- [Valibot](https://valibot.dev/) - Lightweight schema validation library for TypeScript.
- [Laravel Validation](https://laravel.com/docs/validation) - Backend validation for Laravel requests.
- [Laravel Form Requests](https://laravel.com/docs/validation#form-request-validation) - Dedicated request classes for validation and authorization.
- [Precognition](https://laravel.com/docs/precognition) - Laravel package for live validation without duplicating validation rules in the frontend.

## Database and ORM

- [Eloquent ORM](https://laravel.com/docs/eloquent) - Laravel's active record ORM for database models and relationships.
- [Laravel Migrations](https://laravel.com/docs/migrations) - Version control for database schema changes.
- [Laravel Seeders](https://laravel.com/docs/seeding) - Seed databases with test, demo, or default data.
- [Prisma](https://www.prisma.io/) - Type-safe ORM for TypeScript and Next.js applications.
- [Drizzle ORM](https://orm.drizzle.team/) - TypeScript ORM with SQL-like syntax.
- [PostgreSQL](https://www.postgresql.org/) - Reliable relational database for production applications.
- [MySQL](https://www.mysql.com/) - Popular relational database commonly used with Laravel.
- [Neon](https://neon.com/) - Serverless PostgreSQL platform.
- [PlanetScale](https://planetscale.com/) - Serverless MySQL platform.
- [Supabase](https://supabase.com/) - Postgres-based backend platform with auth, storage, realtime, and edge functions.
- [Redis](https://redis.io/) - In-memory data store for queues, cache, sessions, and realtime use cases.

## File Uploads and Media

- [Spatie Laravel Media Library](https://github.com/spatie/laravel-medialibrary) - Associate files with Eloquent models and manage media collections.
- [Laravel Filesystem](https://laravel.com/docs/filesystem) - Work with local, S3, and cloud file storage.
- [Intervention Image](https://image.intervention.io/) - Image handling and manipulation for PHP.
- [Cloudinary](https://cloudinary.com/documentation) - Image and video storage, transformation, optimization, and delivery.
- [UploadThing](https://uploadthing.com/) - File uploads for modern TypeScript and Next.js applications.
- [Uppy](https://uppy.io/) - JavaScript file uploader with dashboard UI, resumable uploads, and cloud integrations.
- [FilePond](https://pqina.nl/filepond/) - JavaScript file upload library with image previews and plugins.
- [AWS S3](https://aws.amazon.com/s3/) - Object storage for production file uploads and backups.
- [MinIO](https://min.io/) - Self-hosted S3-compatible object storage.

## Payments and Billing

- [Laravel Cashier Stripe](https://laravel.com/docs/billing) - Stripe billing and subscription management for Laravel.
- [Laravel Cashier Paddle](https://laravel.com/docs/cashier-paddle) - Paddle billing and subscription management for Laravel.
- [Stripe](https://stripe.com/docs) - Payments, subscriptions, invoices, checkout, and billing tools.
- [Paddle](https://developer.paddle.com/) - Merchant of record platform for SaaS payments.
- [PayPal JS SDK](https://developer.paypal.com/sdk/js/) - PayPal checkout integration for frontend applications.
- [Paystack](https://paystack.com/docs/) - Payments platform commonly used in African markets.
- [Flutterwave](https://developer.flutterwave.com/docs) - Payment platform for cards, mobile money, bank transfers, and other payment methods.
- [M-Pesa Daraja API](https://developer.safaricom.co.ke/) - Safaricom M-Pesa API for Kenyan mobile money integrations.

## Queues and Background Jobs

- [Laravel Queues](https://laravel.com/docs/queues) - Queue system for background processing.
- [Laravel Horizon](https://laravel.com/docs/horizon) - Queue dashboard and monitoring for Redis queues.
- [Redis](https://redis.io/) - Queue backend commonly used with Laravel.
- [Laravel Scheduler](https://laravel.com/docs/scheduling) - Task scheduling for recurring jobs.
- [Laravel Events](https://laravel.com/docs/events) - Event-driven backend workflows.
- [Laravel Listeners](https://laravel.com/docs/events#defining-listeners) - Process application events in a clean structure.
- [BullMQ](https://docs.bullmq.io/) - Queue system for Node.js applications.
- [Inngest](https://www.inngest.com/) - Durable background jobs and workflows for TypeScript apps.

## Notifications

- [Laravel Notifications](https://laravel.com/docs/notifications) - Send notifications through mail, database, broadcast, SMS, Slack, and custom channels.
- [Laravel Mail](https://laravel.com/docs/mail) - Email sending and mailable classes for Laravel.
- [Resend](https://resend.com/docs) - Email API for developers.
- [Postmark](https://postmarkapp.com/developer) - Transactional email service.
- [Mailgun](https://documentation.mailgun.com/) - Email API and SMTP service.
- [Twilio](https://www.twilio.com/docs) - SMS, WhatsApp, voice, and messaging APIs.
- [Vonage](https://developer.vonage.com/) - SMS, voice, verification, and communication APIs.
- [Pusher](https://pusher.com/docs/) - Realtime events, notifications, and WebSocket messaging.
- [Laravel Reverb](https://laravel.com/docs/reverb) - First-party WebSocket server for Laravel broadcasting.

## Search

- [Laravel Scout](https://laravel.com/docs/scout) - Driver-based full-text search for Laravel models.
- [Meilisearch](https://www.meilisearch.com/docs) - Fast open-source search engine with great developer experience.
- [Algolia](https://www.algolia.com/doc/) - Hosted search platform with fast indexing and search UI tools.
- [Typesense](https://typesense.org/docs/) - Open-source typo-tolerant search engine.
- [Elasticsearch](https://www.elastic.co/elasticsearch) - Distributed search and analytics engine.
- [PostgreSQL Full Text Search](https://www.postgresql.org/docs/current/textsearch.html) - Built-in full-text search for PostgreSQL.

## Admin Panels

- [Filament](https://filamentphp.com/) - Laravel admin panel builder using Livewire.
- [Laravel Nova](https://nova.laravel.com/) - Official Laravel administration panel.
- [Backpack for Laravel](https://backpackforlaravel.com/) - Admin panel and CRUD builder for Laravel.
- [Orchid Platform](https://orchid.software/) - Laravel admin platform for back-office applications.
- [React Admin](https://marmelab.com/react-admin/) - React framework for building admin apps.
- [Refine](https://refine.dev/) - React-based framework for internal tools, dashboards, and admin panels.
- [Tremor](https://www.tremor.so/) - Dashboard UI components for React.
- [TanStack Table](https://tanstack.com/table/latest) - Headless table library for React and other frameworks.

## UI and Design Systems

- [shadcn/ui](https://ui.shadcn.com/) - Beautifully designed components built with Radix UI and Tailwind CSS.
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework.
- [Radix UI](https://www.radix-ui.com/) - Accessible unstyled UI primitives for React.
- [Lucide React](https://lucide.dev/) - Icon library for React and other frameworks.
- [Framer Motion](https://motion.dev/) - Animation library for React.
- [Headless UI](https://headlessui.com/) - Unstyled accessible UI components.
- [DaisyUI](https://daisyui.com/) - Tailwind CSS component library.
- [NextUI/HeroUI](https://www.heroui.com/) - React UI library for modern applications.
- [MUI](https://mui.com/) - React component library based on Material Design.
- [Ant Design](https://ant.design/) - Enterprise-grade React UI library.
- [Recharts](https://recharts.org/) - Charting library for React.
- [Nivo](https://nivo.rocks/) - Data visualization components for React.

## Testing

- [Pest](https://pestphp.com/) - Elegant PHP testing framework commonly used with Laravel.
- [PHPUnit](https://phpunit.de/) - Standard PHP testing framework.
- [Laravel Testing](https://laravel.com/docs/testing) - Official Laravel testing documentation.
- [Laravel Dusk](https://laravel.com/docs/dusk) - Browser testing for Laravel applications.
- [Playwright](https://playwright.dev/) - End-to-end testing for modern web applications.
- [Cypress](https://www.cypress.io/) - End-to-end and component testing for frontend applications.
- [Vitest](https://vitest.dev/) - Fast unit testing framework for Vite and modern JavaScript.
- [Testing Library](https://testing-library.com/) - Utilities for testing UI components in a user-focused way.
- [MSW](https://mswjs.io/) - Mock Service Worker for API mocking in frontend tests.
- [FakerPHP](https://fakerphp.github.io/) - Generate fake data for tests and seeders.
- [Laravel Factories](https://laravel.com/docs/eloquent-factories) - Generate model test data in Laravel.

## Code Quality

- [Laravel Pint](https://laravel.com/docs/pint) - Opinionated PHP code style fixer for Laravel.
- [PHPStan](https://phpstan.org/) - Static analysis tool for PHP.
- [Larastan](https://github.com/larastan/larastan) - PHPStan extension for Laravel.
- [Rector](https://getrector.com/) - Automated PHP refactoring and upgrade tool.
- [ESLint](https://eslint.org/) - JavaScript and TypeScript linting.
- [Prettier](https://prettier.io/) - Code formatter for JavaScript, TypeScript, CSS, JSON, Markdown, and more.
- [TypeScript](https://www.typescriptlang.org/) - Strongly typed JavaScript.
- [Husky](https://typicode.github.io/husky/) - Git hooks for running checks before commits.
- [lint-staged](https://github.com/lint-staged/lint-staged) - Run linters against staged files.
- [Commitlint](https://commitlint.js.org/) - Enforce conventional commit messages.
- [Conventional Commits](https://www.conventionalcommits.org/) - Commit message convention for readable project history.

## Security

- [Laravel Security](https://laravel.com/docs/security) - Official Laravel security guidance.
- [Laravel CSRF Protection](https://laravel.com/docs/csrf) - Cross-site request forgery protection.
- [Laravel Encryption](https://laravel.com/docs/encryption) - Encrypt and decrypt values securely.
- [Laravel Hashing](https://laravel.com/docs/hashing) - Password hashing using secure algorithms.
- [Laravel Signed URLs](https://laravel.com/docs/urls#signed-urls) - Generate signed routes and temporary signed URLs.
- [Laravel Rate Limiting](https://laravel.com/docs/routing#rate-limiting) - Protect sensitive endpoints from abuse.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) - Common web application security risks.
- [Snyk](https://snyk.io/) - Dependency vulnerability scanning.
- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot) - Automated dependency alerts and updates.
- [Socket](https://socket.dev/) - Supply chain security for JavaScript dependencies.
- [Trivy](https://trivy.dev/) - Vulnerability scanner for containers, dependencies, and infrastructure.
- [Semgrep](https://semgrep.dev/) - Static analysis for security and code quality.

## DevOps and Deployment

- [Laravel Forge](https://forge.laravel.com/) - Server provisioning and deployment platform for Laravel.
- [Laravel Vapor](https://vapor.laravel.com/) - Serverless deployment platform for Laravel on AWS.
- [Envoyer](https://envoyer.io/) - Zero-downtime PHP deployment.
- [Ploi](https://ploi.io/) - Server management and deployment platform.
- [Vercel](https://vercel.com/) - Deployment platform commonly used for Next.js.
- [DigitalOcean](https://www.digitalocean.com/) - Cloud platform for droplets, managed databases, Kubernetes, and object storage.
- [AWS](https://aws.amazon.com/) - Cloud infrastructure for production applications.
- [Railway](https://railway.app/) - Application deployment platform.
- [Render](https://render.com/) - Cloud platform for apps, databases, and background workers.
- [Docker](https://www.docker.com/) - Containerization platform.
- [Docker Compose](https://docs.docker.com/compose/) - Define and run multi-container applications.
- [GitHub Actions](https://docs.github.com/en/actions) - CI/CD automation for GitHub repositories.
- [Coolify](https://coolify.io/) - Self-hosted deployment platform.
- [Dokploy](https://dokploy.com/) - Self-hosted deployment platform for apps, databases, and services.

## Monitoring and Debugging

- [Laravel Telescope](https://laravel.com/docs/telescope) - Debug assistant for Laravel development.
- [Laravel Pulse](https://laravel.com/docs/pulse) - Application usage and performance insights.
- [Laravel Horizon](https://laravel.com/docs/horizon) - Redis queue monitoring dashboard.
- [Sentry](https://sentry.io/) - Error tracking and performance monitoring.
- [Bugsnag](https://www.bugsnag.com/) - Error monitoring for applications.
- [Logtail/Better Stack](https://betterstack.com/) - Logs, uptime monitoring, and incident management.
- [Grafana](https://grafana.com/) - Observability dashboards.
- [Prometheus](https://prometheus.io/) - Metrics and monitoring system.
- [OpenTelemetry](https://opentelemetry.io/) - Observability framework for traces, metrics, and logs.
- [PostHog](https://posthog.com/) - Product analytics, feature flags, session replay, and event tracking.
- [Vercel Analytics](https://vercel.com/analytics) - Analytics for frontend applications deployed on Vercel.
- [Vercel Speed Insights](https://vercel.com/docs/speed-insights) - Real user performance insights for web apps.

## Architecture Resources

- [Laravel Documentation](https://laravel.com/docs) - Official Laravel documentation.
- [Next.js Documentation](https://nextjs.org/docs) - Official Next.js documentation.
- [Laravel API Resources](https://laravel.com/docs/eloquent-resources) - Build clean JSON API responses.
- [Laravel Broadcasting](https://laravel.com/docs/broadcasting) - Build realtime applications with events and WebSockets.
- [Next.js Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching) - Data fetching patterns for App Router.
- [Next.js Caching](https://nextjs.org/docs/app/building-your-application/caching) - Understand Next.js caching behavior.
- [Next.js Authentication Patterns](https://nextjs.org/docs/app/building-your-application/authentication) - Auth patterns for modern Next.js applications.
- [Twelve-Factor App](https://12factor.net/) - Principles for building scalable software-as-a-service applications.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Practical security guidance for web applications.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - Learn system design concepts and architecture patterns.
- [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability) - Scalability, availability, and performance resources.

