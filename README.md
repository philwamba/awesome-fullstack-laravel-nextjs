# Awesome Laravel Next.js API Stack

> A curated list of production-ready Laravel API and Next.js packages, tools, starter kits, integrations, and architecture resources for building modern full-stack applications.

Laravel is a strong backend framework for APIs, authentication, queues, notifications, jobs, payments, file handling, permissions, and business logic.

Next.js is a strong frontend framework for React applications, dashboards, SaaS products, SEO pages, customer portals, admin panels, and API-driven interfaces.

This list focuses on tools that work well when Laravel is used as the backend API and Next.js is used as the frontend application.

## Contents

- [Starter Kits](#starter-kits)
- [Laravel API Core](#laravel-api-core)
- [Laravel API Authentication](#laravel-api-authentication)
- [Laravel Authorization and Permissions](#laravel-authorization-and-permissions)
- [Laravel API Resources and Data](#laravel-api-resources-and-data)
- [Laravel API Querying and Filtering](#laravel-api-querying-and-filtering)
- [Laravel API Documentation](#laravel-api-documentation)
- [Laravel File Uploads and Media](#laravel-file-uploads-and-media)
- [Laravel Payments and Billing](#laravel-payments-and-billing)
- [Laravel Queues and Jobs](#laravel-queues-and-jobs)
- [Laravel Notifications and Messaging](#laravel-notifications-and-messaging)
- [Laravel Search](#laravel-search)
- [Laravel Testing](#laravel-testing)
- [Laravel Code Quality](#laravel-code-quality)
- [Laravel Security](#laravel-security)
- [Laravel Monitoring and Debugging](#laravel-monitoring-and-debugging)
- [Next.js Core](#nextjs-core)
- [Next.js Authentication](#nextjs-authentication)
- [Next.js API Clients and Data Fetching](#nextjs-api-clients-and-data-fetching)
- [Next.js Forms and Validation](#nextjs-forms-and-validation)
- [Next.js State Management](#nextjs-state-management)
- [Next.js Dates and Time](#nextjs-dates-and-time)
- [Next.js Tables and Data Grids](#nextjs-tables-and-data-grids)
- [Next.js UI and Styling](#nextjs-ui-and-styling)
- [Next.js Charts and Dashboards](#nextjs-charts-and-dashboards)
- [Next.js File Uploads](#nextjs-file-uploads)
- [Next.js Testing](#nextjs-testing)
- [DevOps and Deployment](#devops-and-deployment)
- [Suggested Stack](#suggested-stack)
- [Contributing](#contributing)

## Starter Kits

- [Laravel Starter Kits](https://laravel.com/starter-kits) - Official Laravel starter kits for quickly scaffolding authentication and application structure.
- [Laravel Breeze Next.js](https://github.com/laravel/breeze-next) - Official Next.js frontend implementation for Laravel Breeze using Laravel Sanctum.
- [Next.js](https://nextjs.org/) - React framework for building production web applications.
- [Create Next App](https://nextjs.org/docs/app/api-reference/cli/create-next-app) - Official CLI for creating Next.js applications.
- [Laravel Installer](https://laravel.com/docs/installation) - Official Laravel project installer.
- [Laravel Sail](https://laravel.com/docs/sail) - Docker-based local development environment for Laravel.

## Laravel API Core

- [Laravel](https://laravel.com/) - PHP framework for APIs, web apps, queues, events, notifications, jobs, and backend workflows.
- [Laravel Routing](https://laravel.com/docs/routing) - Route groups, API routes, middleware, route model binding, and rate limiting.
- [Laravel Controllers](https://laravel.com/docs/controllers) - Organize API request handling.
- [Laravel Form Requests](https://laravel.com/docs/validation#form-request-validation) - Dedicated validation and authorization classes for API requests.
- [Laravel API Resources](https://laravel.com/docs/eloquent-resources) - Transform Eloquent models and collections into JSON responses.
- [Laravel Middleware](https://laravel.com/docs/middleware) - Filter API requests for authentication, throttling, localization, tenant resolution, and more.
- [Laravel Rate Limiting](https://laravel.com/docs/routing#rate-limiting) - Protect API endpoints from abuse.
- [Laravel Events](https://laravel.com/docs/events) - Build event-driven API workflows.
- [Laravel Jobs](https://laravel.com/docs/queues) - Move heavy work outside the request-response cycle.

## Laravel API Authentication

- [Laravel Sanctum](https://laravel.com/docs/sanctum) - Lightweight authentication for SPAs, mobile apps, and API tokens.
- [Laravel Passport](https://laravel.com/docs/passport) - OAuth2 server implementation for Laravel APIs.
- [Laravel Socialite](https://laravel.com/docs/socialite) - OAuth authentication with providers like Google, GitHub, Facebook, and more.
- [Laravel Fortify](https://laravel.com/docs/fortify) - Backend authentication implementation for custom frontend apps.
- [Spatie Laravel Login Link](https://github.com/spatie/laravel-login-link) - Generate temporary login links.
- [Propaganistas Laravel Phone](https://github.com/Propaganistas/Laravel-Phone) - Phone number validation and formatting for Laravel.
- [Laravel OTP](https://github.com/ichtrojan/laravel-otp) - One-time password generation and validation.
- [PragmaRX Google2FA Laravel](https://github.com/antonioribeiro/google2fa-laravel) - Two-factor authentication for Laravel.

## Laravel Authorization and Permissions

- [Spatie Laravel Permission](https://github.com/spatie/laravel-permission) - Roles and permissions for Laravel applications.
- [Laravel Gates and Policies](https://laravel.com/docs/authorization) - First-party authorization for models and actions.
- [Spatie Laravel Multitenancy](https://github.com/spatie/laravel-multitenancy) - Build multi-tenant Laravel applications.
- [Stancl Tenancy](https://tenancyforlaravel.com/) - Multi-tenancy package for Laravel.
- [Laravel Pennant](https://laravel.com/docs/pennant) - Feature flags for controlled rollouts and permission-based features.

## Laravel API Resources and Data

- [Laravel API Resources](https://laravel.com/docs/eloquent-resources) - Native JSON transformation for models and collections.
- [Spatie Laravel Data](https://github.com/spatie/laravel-data) - Data transfer objects, validation, transformation, and typed API data.
- [Spatie Laravel TypeScript Transformer](https://github.com/spatie/typescript-transformer) - Transform PHP classes into TypeScript types.
- [Spatie Laravel TypeScript Transformer Package](https://github.com/spatie/laravel-typescript-transformer) - Generate TypeScript definitions from Laravel data structures.
- [Laravel JSON:API](https://laraveljsonapi.io/) - Build JSON:API-compliant Laravel APIs.
- [Fractal](https://fractal.thephpleague.com/) - Transform complex data structures into API responses.
- [Saloon](https://docs.saloon.dev/) - Build clean API integrations and SDK-style HTTP clients in PHP.
- [Laravel Actions](https://www.laravelactions.com/) - Organize application logic into reusable action classes.

## Laravel API Querying and Filtering

- [Spatie Laravel Query Builder](https://github.com/spatie/laravel-query-builder) - Filter, sort, include relationships, and select fields from API requests.
- [Eloquent Filter](https://github.com/Tucker-Eric/EloquentFilter) - Add model filtering through request parameters.
- [Laravel Scout](https://laravel.com/docs/scout) - Driver-based full-text search for Eloquent models.
- [Meilisearch](https://www.meilisearch.com/docs) - Fast search engine that works well with Laravel Scout.
- [Typesense](https://typesense.org/docs/) - Typo-tolerant search engine for API search features.
- [Algolia](https://www.algolia.com/doc/) - Hosted search platform for fast search experiences.
- [Spatie Searchable](https://github.com/spatie/laravel-searchable) - Search across multiple Laravel models.

Spatie Query Builder is especially important for API projects because it handles filtering, sorting, includes, and field selection through request query parameters. Scramble also documents support around Query Builder and describes it as useful for API work because it follows JSON:API-style query parameter conventions. :contentReference[oaicite:1]{index=1}

## Laravel API Documentation

- [Scramble](https://scramble.dedoc.co/) - Generate OpenAPI documentation for Laravel APIs.
- [Scribe](https://scribe.knuckles.wtf/) - Generate human-friendly API documentation for Laravel.
- [OpenAPI Generator](https://openapi-generator.tech/) - Generate clients, SDKs, and docs from OpenAPI specs.
- [Swagger UI](https://swagger.io/tools/swagger-ui/) - Render OpenAPI documentation.
- [Redoc](https://redocly.com/redoc/) - Generate clean API reference documentation.
- [Stoplight Elements](https://stoplight.io/open-source/elements) - API documentation UI components.
- [Scalar](https://scalar.com/) - Modern API reference documentation and API client tools.
- [Postman](https://www.postman.com/) - API testing, collections, and documentation.
- [Insomnia](https://insomnia.rest/) - API client for testing REST, GraphQL, and gRPC APIs.

Scramble is a strong Laravel API documentation option because it generates OpenAPI documentation and supports Spatie Laravel Data and Spatie Laravel Query Builder. :contentReference[oaicite:2]{index=2}

## Laravel File Uploads and Media

- [Spatie Laravel Media Library](https://github.com/spatie/laravel-medialibrary) - Associate files with Eloquent models and manage media collections.
- [Laravel Filesystem](https://laravel.com/docs/filesystem) - Store files locally, on S3, or on other cloud disks.
- [Intervention Image](https://image.intervention.io/) - Image manipulation for PHP.
- [Spatie Image](https://github.com/spatie/image) - Image manipulation package by Spatie.
- [Spatie Image Optimizer](https://github.com/spatie/image-optimizer) - Optimize images before storage or delivery.
- [Laravel Excel](https://laravel-excel.com/) - Import and export Excel and CSV files.
- [Laravel DOMPDF](https://github.com/barryvdh/laravel-dompdf) - Generate PDFs from Laravel views.
- [Spatie Browsershot](https://github.com/spatie/browsershot) - Convert HTML pages to images or PDFs using headless Chrome.
- [Cloudinary Laravel SDK](https://cloudinary.com/documentation/laravel_integration) - Upload and transform media through Cloudinary.
- [MinIO](https://min.io/) - Self-hosted S3-compatible object storage.

## Laravel Payments and Billing

- [Laravel Cashier Stripe](https://laravel.com/docs/billing) - Stripe subscriptions and billing for Laravel.
- [Laravel Cashier Paddle](https://laravel.com/docs/cashier-paddle) - Paddle subscriptions and billing for Laravel.
- [Stripe PHP](https://github.com/stripe/stripe-php) - Official Stripe PHP SDK.
- [PayPal PHP SDK](https://developer.paypal.com/api/rest/) - PayPal integration resources.
- [Paystack PHP](https://github.com/yabacon/paystack-php) - Paystack integration for PHP.
- [Flutterwave PHP](https://developer.flutterwave.com/docs/integration-guides/php) - Flutterwave payment integration.
- [M-Pesa Daraja API](https://developer.safaricom.co.ke/) - Safaricom M-Pesa API for Kenyan mobile money payments.
- [Omnipay](https://omnipay.thephpleague.com/) - Payment processing abstraction for PHP.

## Laravel Queues and Jobs

- [Laravel Queues](https://laravel.com/docs/queues) - Queue jobs for background processing.
- [Laravel Horizon](https://laravel.com/docs/horizon) - Redis queue dashboard and monitoring.
- [Laravel Scheduler](https://laravel.com/docs/scheduling) - Schedule recurring jobs.
- [Laravel Bus Batches](https://laravel.com/docs/queues#job-batching) - Batch multiple jobs and track progress.
- [Spatie Laravel Queueable Action](https://github.com/spatie/laravel-queueable-action) - Queue action classes.
- [Spatie Laravel Schedule Monitor](https://github.com/spatie/laravel-schedule-monitor) - Monitor scheduled tasks.
- [Spatie Laravel Failed Job Monitor](https://github.com/spatie/laravel-failed-job-monitor) - Get notified when queued jobs fail.
- [Laravel Reverb](https://laravel.com/docs/reverb) - First-party WebSocket server for realtime applications.

## Laravel Notifications and Messaging

- [Laravel Notifications](https://laravel.com/docs/notifications) - Send notifications through mail, database, broadcast, SMS, Slack, and custom channels.
- [Laravel Mail](https://laravel.com/docs/mail) - Send transactional emails from Laravel.
- [Spatie Laravel Database Mail Templates](https://github.com/spatie/laravel-database-mail-templates) - Store mail templates in the database.
- [Spatie Laravel Mail Preview](https://github.com/spatie/laravel-mail-preview) - Preview emails during development.
- [Laravel Notification Channels](https://laravel-notification-channels.com/) - Community notification channels for Laravel.
- [Twilio PHP SDK](https://github.com/twilio/twilio-php) - SMS, WhatsApp, and voice API.
- [Vonage PHP SDK](https://github.com/Vonage/vonage-php-sdk-core) - SMS and communication APIs.
- [Pusher Channels](https://pusher.com/channels) - Realtime notifications and events.
- [Ably](https://ably.com/) - Realtime messaging and WebSocket infrastructure.

## Laravel Search

- [Laravel Scout](https://laravel.com/docs/scout) - Search abstraction for Eloquent models.
- [Meilisearch Laravel Scout Driver](https://github.com/meilisearch/meilisearch-laravel-scout) - Meilisearch driver for Laravel Scout.
- [Algolia Scout Driver](https://www.algolia.com/doc/framework-integration/laravel/getting-started/introduction-to-scout-extended/) - Algolia integration with Laravel Scout.
- [Typesense Laravel Scout Driver](https://github.com/typesense/laravel-scout-typesense-driver) - Typesense driver for Laravel Scout.
- [Spatie Searchable](https://github.com/spatie/laravel-searchable) - Search through multiple models.
- [Laravel Like Search](https://github.com/spatie/laravel-searchable) - Useful for simple application search before adding a full search engine.

## Laravel Testing

- [Pest](https://pestphp.com/) - Elegant PHP testing framework.
- [PHPUnit](https://phpunit.de/) - Standard PHP testing framework.
- [Laravel Testing](https://laravel.com/docs/testing) - Official Laravel testing tools.
- [Laravel Dusk](https://laravel.com/docs/dusk) - Browser testing for Laravel apps.
- [FakerPHP](https://fakerphp.github.io/) - Generate fake data for tests and seeders.
- [Mockery](https://github.com/mockery/mockery) - PHP mocking framework.
- [Pest Plugin Laravel](https://pestphp.com/docs/plugins#laravel) - Pest plugin for Laravel.
- [Pest Architecture Testing](https://pestphp.com/docs/arch-testing) - Test architectural rules.
- [Saloon Testing](https://docs.saloon.dev/the-basics/testing) - Test third-party API integrations.

## Laravel Code Quality

- [Laravel Pint](https://laravel.com/docs/pint) - Laravel code style fixer.
- [PHPStan](https://phpstan.org/) - Static analysis for PHP.
- [Larastan](https://github.com/larastan/larastan) - PHPStan extension for Laravel.
- [Rector](https://getrector.com/) - Automated PHP refactoring and upgrades.
- [PHP CS Fixer](https://cs.symfony.com/) - PHP code style fixer.
- [PHP Insights](https://phpinsights.com/) - Code quality, architecture, complexity, and style checks.
- [Deptrac](https://qossmic.github.io/deptrac/) - Enforce architectural layers in PHP projects.
- [Composer Normalize](https://github.com/ergebnis/composer-normalize) - Normalize `composer.json`.

## Laravel Security

- [Laravel Security Docs](https://laravel.com/docs/security) - Official Laravel security guidance.
- [Laravel Hashing](https://laravel.com/docs/hashing) - Secure password hashing.
- [Laravel Encryption](https://laravel.com/docs/encryption) - Encrypt and decrypt sensitive values.
- [Laravel Signed URLs](https://laravel.com/docs/urls#signed-urls) - Signed and temporary signed URLs.
- [Laravel Rate Limiting](https://laravel.com/docs/routing#rate-limiting) - API abuse protection.
- [Spatie Laravel Csp](https://github.com/spatie/laravel-csp) - Content Security Policy headers.
- [Spatie Laravel Honeypot](https://github.com/spatie/laravel-honeypot) - Prevent spam submissions.
- [Spatie Laravel Backup](https://github.com/spatie/laravel-backup) - Backup application files and databases.
- [Spatie Laravel Health](https://github.com/spatie/laravel-health) - Monitor application health checks.
- [Roave Security Advisories](https://github.com/Roave/SecurityAdvisories) - Prevent installing PHP packages with known security issues.
- [Enlightn](https://www.laravel-enlightn.com/) - Security and performance analysis for Laravel apps.

## Laravel Monitoring and Debugging

- [Laravel Telescope](https://laravel.com/docs/telescope) - Debug requests, jobs, exceptions, queries, mail, notifications, and more.
- [Laravel Pulse](https://laravel.com/docs/pulse) - Application performance and usage insights.
- [Laravel Horizon](https://laravel.com/docs/horizon) - Queue monitoring dashboard.
- [Laravel Debugbar](https://github.com/barryvdh/laravel-debugbar) - Debug toolbar for Laravel development.
- [Spatie Laravel Ray](https://github.com/spatie/laravel-ray) - Debug Laravel apps with Ray.
- [Spatie Laravel Webhook Client](https://github.com/spatie/laravel-webhook-client) - Receive and verify webhooks.
- [Spatie Laravel Webhook Server](https://github.com/spatie/laravel-webhook-server) - Send signed webhooks.
- [Sentry Laravel](https://docs.sentry.io/platforms/php/guides/laravel/) - Error tracking and performance monitoring.
- [Bugsnag Laravel](https://docs.bugsnag.com/platforms/php/laravel/) - Error monitoring for Laravel apps.

## Next.js Core

- [Next.js](https://nextjs.org/) - React framework for production web applications.
- [Next.js App Router](https://nextjs.org/docs/app) - Modern routing system with layouts, loading states, server components, and nested routes.
- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers) - Build API routes in the App Router.
- [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) - Run logic before a request completes.
- [Next.js Metadata API](https://nextjs.org/docs/app/building-your-application/optimizing/metadata) - Manage SEO metadata.
- [Next.js Image](https://nextjs.org/docs/app/api-reference/components/image) - Image optimization.
- [Next.js Font](https://nextjs.org/docs/app/api-reference/components/font) - Font optimization.
- [Turbopack](https://nextjs.org/docs/architecture/turbopack) - Fast bundler for Next.js development.

## Next.js Authentication

- [Auth.js / NextAuth.js](https://authjs.dev/) - Authentication for Next.js and modern JavaScript apps.
- [NextAuth Credentials Provider](https://authjs.dev/getting-started/authentication/credentials) - Useful when authenticating against a Laravel API.
- [Better Auth](https://www.better-auth.com/) - TypeScript authentication framework.
- [Lucia Auth](https://lucia-auth.com/) - Lightweight authentication library.
- [Clerk](https://clerk.com/docs/nextjs) - Hosted authentication and user management.
- [Firebase Auth](https://firebase.google.com/docs/auth) - Hosted authentication from Firebase.
- [Supabase Auth](https://supabase.com/docs/guides/auth) - Authentication with Supabase.
- [Jose](https://github.com/panva/jose) - JavaScript library for JWT, JWS, JWE, JWK, and related standards.
- [jwt-decode](https://github.com/auth0/jwt-decode) - Decode JWTs in frontend apps.

## Next.js API Clients and Data Fetching

- [TanStack Query](https://tanstack.com/query/latest) - Server state, caching, retries, pagination, mutations, and background refetching.
- [SWR](https://swr.vercel.app/) - React hooks for data fetching and caching.
- [Axios](https://axios-http.com/) - Promise-based HTTP client.
- [Ky](https://github.com/sindresorhus/ky) - Small HTTP client based on Fetch.
- [ofetch](https://github.com/unjs/ofetch) - Better fetch API with useful defaults.
- [Zodios](https://www.zodios.org/) - Type-safe API client using Zod schemas.
- [Orval](https://orval.dev/) - Generate TypeScript API clients from OpenAPI specs.
- [openapi-typescript](https://openapi-ts.dev/) - Generate TypeScript types from OpenAPI schemas.
- [openapi-fetch](https://openapi-ts.dev/openapi-fetch/) - Type-safe fetch client for OpenAPI APIs.
- [GraphQL Request](https://github.com/jasonkuhrt/graphql-request) - Minimal GraphQL client.
- [Apollo Client](https://www.apollographql.com/docs/react/) - GraphQL client for React.
- [Urql](https://urql.dev/) - Lightweight GraphQL client.

TanStack Query is one of the most important packages for a Laravel API + Next.js frontend because it handles server-state concerns like caching, refetching, mutations, retries, and pagination. Recent React/Next.js ecosystem discussions continue to treat it as a core productivity package. :contentReference[oaicite:3]{index=3}

## Next.js Forms and Validation

- [React Hook Form](https://react-hook-form.com/) - Performant form management for React.
- [Zod](https://zod.dev/) - TypeScript-first schema validation.
- [React Hook Form Resolvers](https://github.com/react-hook-form/resolvers) - Connect React Hook Form with Zod, Yup, Valibot, Ajv, and more.
- [Yup](https://github.com/jquense/yup) - JavaScript schema validation.
- [Valibot](https://valibot.dev/) - Lightweight schema validation.
- [ArkType](https://arktype.io/) - TypeScript-native runtime validation.
- [Conform](https://conform.guide/) - Form validation library with progressive enhancement.
- [TanStack Form](https://tanstack.com/form/latest) - Headless form state management.
- [Formik](https://formik.org/) - Form library for React.
- [React Dropzone](https://react-dropzone.js.org/) - File drag-and-drop for React forms.

## Next.js State Management

- [Zustand](https://zustand-demo.pmnd.rs/) - Small, simple state management library.
- [Jotai](https://jotai.org/) - Atomic state management for React.
- [Redux Toolkit](https://redux-toolkit.js.org/) - Official Redux toolset for scalable state management.
- [TanStack Store](https://tanstack.com/store/latest) - Type-safe store for JavaScript and TypeScript.
- [Valtio](https://valtio.pmnd.rs/) - Proxy-based state management.
- [Recoil](https://recoiljs.org/) - State management library for React.
- [XState](https://stately.ai/docs/xstate) - State machines and statecharts.
- [Immer](https://immerjs.github.io/immer/) - Work with immutable state more easily.

## Next.js Dates and Time

- [date-fns](https://date-fns.org/) - Modern JavaScript date utility library.
- [Day.js](https://day.js.org/) - Lightweight date library with Moment-like API.
- [Luxon](https://moment.github.io/luxon/) - Date and time library with timezone support.
- [Temporal Polyfill](https://github.com/tc39/proposal-temporal) - Polyfill for the Temporal date/time API.
- [React Day Picker](https://react-day-picker.js.org/) - Date picker component for React.
- [React Datepicker](https://reactdatepicker.com/) - Date picker component for React.
- [Vaul](https://vaul.emilkowal.ski/) - Drawer component often used in mobile date/time selection flows.

date-fns is a common modern choice because it is modular, tree-shakeable, and has many date manipulation utilities. :contentReference[oaicite:4]{index=4}

## Next.js Tables and Data Grids

- [TanStack Table](https://tanstack.com/table/latest) - Headless table library for React.
- [TanStack Virtual](https://tanstack.com/virtual/latest) - Virtualize long lists and tables.
- [AG Grid](https://www.ag-grid.com/react-data-grid/) - Advanced data grid for enterprise apps.
- [MUI X Data Grid](https://mui.com/x/react-data-grid/) - Data grid for Material UI projects.
- [React Data Table Component](https://github.com/jbetancur/react-data-table-component) - Simple data table component.
- [Material React Table](https://www.material-react-table.com/) - Table component built with Material UI and TanStack Table.
- [Mantine React Table](https://www.mantine-react-table.com/) - Table component built with Mantine and TanStack Table.
- [DataTables](https://datatables.net/) - Classic table plugin, useful in legacy or admin contexts.

## Next.js UI and Styling

- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework.
- [shadcn/ui](https://ui.shadcn.com/) - Copy-and-own component system built with Radix UI and Tailwind CSS.
- [Radix UI](https://www.radix-ui.com/) - Accessible unstyled UI primitives.
- [Lucide React](https://lucide.dev/) - Icon library for React.
- [Framer Motion](https://motion.dev/) - Animation library for React.
- [Headless UI](https://headlessui.com/) - Accessible unstyled UI components.
- [DaisyUI](https://daisyui.com/) - Tailwind CSS component classes.
- [HeroUI](https://www.heroui.com/) - React UI library.
- [MUI](https://mui.com/) - React component library.
- [Ant Design](https://ant.design/) - Enterprise React UI library.
- [Mantine](https://mantine.dev/) - React components and hooks.
- [Chakra UI](https://chakra-ui.com/) - Component library for React.
- [Sonner](https://sonner.emilkowal.ski/) - Toast notifications for React.
- [React Hot Toast](https://react-hot-toast.com/) - Toast notifications.
- [CMDK](https://cmdk.paco.me/) - Command menu component for React.
- [Kbar](https://kbar.vercel.app/) - Command palette for React apps.

## Next.js Charts and Dashboards

- [Recharts](https://recharts.org/) - Charting library for React.
- [Nivo](https://nivo.rocks/) - Data visualization components.
- [Tremor](https://www.tremor.so/) - Dashboard components for React.
- [ECharts](https://echarts.apache.org/) - Powerful charting library.
- [React ECharts](https://github.com/hustcc/echarts-for-react) - React wrapper for ECharts.
- [Visx](https://airbnb.io/visx/) - Low-level visualization primitives.
- [Chart.js](https://www.chartjs.org/) - Popular charting library.
- [React Chartjs 2](https://react-chartjs-2.js.org/) - React wrapper for Chart.js.
- [ApexCharts](https://apexcharts.com/) - Interactive charts.
- [React ApexCharts](https://github.com/apexcharts/react-apexcharts) - React wrapper for ApexCharts.

## Next.js File Uploads

- [UploadThing](https://uploadthing.com/) - File uploads for TypeScript and Next.js.
- [Uppy](https://uppy.io/) - File uploader with dashboard UI and resumable uploads.
- [React Dropzone](https://react-dropzone.js.org/) - Drag-and-drop file upload component.
- [FilePond](https://pqina.nl/filepond/) - File upload library with previews and plugins.
- [Cloudinary React SDK](https://cloudinary.com/documentation/react_integration) - Cloudinary uploads and transformations in React.
- [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/) - Upload files to S3-compatible storage.
- [Tus](https://tus.io/) - Resumable upload protocol.
- [Fine Uploader](https://fineuploader.com/) - File upload library for complex upload flows.

## Next.js Utilities

- [nuqs](https://nuqs.47ng.com/) - Type-safe search params state manager for Next.js.
- [clsx](https://github.com/lukeed/clsx) - Utility for constructing class names.
- [tailwind-merge](https://github.com/dcastil/tailwind-merge) - Merge Tailwind CSS classes safely.
- [class-variance-authority](https://cva.style/docs) - Build variant-based component APIs.
- [nanoid](https://github.com/ai/nanoid) - Tiny unique ID generator.
- [slugify](https://github.com/simov/slugify) - Convert strings into slugs.
- [qs](https://github.com/ljharb/qs) - Query string parser and stringifier.
- [query-string](https://github.com/sindresorhus/query-string) - Parse and stringify URL query strings.
- [usehooks-ts](https://usehooks-ts.com/) - Collection of React hooks.
- [React Use](https://github.com/streamich/react-use) - Useful React hooks.
- [Zod to JSON Schema](https://github.com/StefanTerdell/zod-to-json-schema) - Convert Zod schemas to JSON Schema.
- [SuperJSON](https://github.com/flightcontrolhq/superjson) - Serialize dates, maps, sets, and other rich data types.

## Next.js Testing

- [Playwright](https://playwright.dev/) - End-to-end testing for modern web apps.
- [Cypress](https://www.cypress.io/) - End-to-end and component testing.
- [Vitest](https://vitest.dev/) - Fast unit testing.
- [Testing Library](https://testing-library.com/) - Test UI the way users interact with it.
- [MSW](https://mswjs.io/) - Mock Service Worker for API mocking.
- [Storybook](https://storybook.js.org/) - Develop and test UI components in isolation.
- [Chromatic](https://www.chromatic.com/) - Visual testing and Storybook publishing.
- [Happy DOM](https://github.com/capricorn86/happy-dom) - DOM implementation for testing.
- [Jest](https://jestjs.io/) - JavaScript testing framework.

## DevOps and Deployment

- [Docker](https://www.docker.com/) - Containerize Laravel and Next.js services.
- [Docker Compose](https://docs.docker.com/compose/) - Run multi-service local environments.
- [GitHub Actions](https://docs.github.com/en/actions) - CI/CD automation.
- [Vercel](https://vercel.com/) - Common hosting platform for Next.js.
- [Laravel Forge](https://forge.laravel.com/) - Server provisioning and Laravel deployment.
- [Laravel Vapor](https://vapor.laravel.com/) - Serverless Laravel deployment on AWS.
- [Envoyer](https://envoyer.io/) - Zero-downtime PHP deployments.
- [Ploi](https://ploi.io/) - Server management and deployment.
- [DigitalOcean](https://www.digitalocean.com/) - Cloud servers, managed databases, Kubernetes, and object storage.
- [AWS](https://aws.amazon.com/) - Cloud infrastructure.
- [Cloudflare](https://www.cloudflare.com/) - DNS, CDN, WAF, Pages, Workers, and security.
- [Coolify](https://coolify.io/) - Self-hosted deployment platform.
- [Dokploy](https://dokploy.com/) - Self-hosted deployment platform.
