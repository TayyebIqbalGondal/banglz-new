# Banglz – Jewelry & Bangle E-Commerce Platform

A full-stack e-commerce application built for a jewelry and bangle retail business. Banglz provides customers with an online shopping experience featuring product discovery, customizable bangle boxes, bundle offers, gift cards, rewards, and secure checkout.

The platform also includes a dedicated administration system for managing products, inventory, customers, orders, payments, shipping, and website content.

## Key Features

### Customer Storefront
- Product catalog with categories, subcategories, collections, tags, materials, styles, sizes, and colors.
- Advanced product filtering and sorting.
- Product variations with regular and member-specific pricing.
- Guest and registered customer shopping carts.
- Automatic cart merging when guests sign in or register.
- Customer wishlists and back-in-stock notifications.
- Customer profiles and order history.

### Shopping & Customization
- Customizable bangle box builder with selectable box sizes, bangle sizes, and colors.
- Three-product bundle builder with reward options.
- Points-based rewards and free-shipping incentives.
- Gift cards with balance tracking and redemption.
- Guest and registered customer checkout.

### Payments & Order Processing
- Stripe Payment Intents integration.
- Stripe customer management and saved payment methods.
- PayPal checkout integration.
- Gift card application and balance validation during checkout.
- Order creation, payment recording, and fulfillment status management.

### Shipping & External Integrations
- Stallion Express API integration for shipping rates and label generation.
- Yotpo reviews API integration.
- Google Maps configuration.
- OpenStreetMap/Nominatim location lookup.
- Automated email delivery for gift cards and customer notifications.

### Administration System
- Protected administrator authentication.
- Product, category, collection, attribute, and inventory management.
- Customer account management.
- Order details, status updates, and fulfillment management.
- Shipping label management.
- Blog, website content, and page settings management.
- Search, filtering, and pagination across administrative listings.

## User Roles

| Role | Capabilities |
|---|---|
| Guest Visitors | Browse products, build carts and bundles, manage session-based wishlists, and checkout without registration. |
| Registered Customers | Manage profiles, access member pricing, save payment methods, view orders, and use rewards and gift cards. |
| Administrators | Manage products, inventory, customers, orders, shipping, collections, and website content. |

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | PHP 8.1, Laravel 10 |
| Frontend | Blade, HTML, CSS, Bootstrap, JavaScript, jQuery |
| Build Tools | Vite, Laravel Vite Plugin |
| Database | MySQL, Eloquent ORM, Laravel Migrations |
| Authentication | Laravel Session Authentication, Sanctum, Custom Middleware |
| Payments | Stripe PHP SDK, Stripe Payment Intents, PayPal REST, Omnipay |
| Shipping | Stallion Express API |
| External Services | Yotpo, Google Maps, OpenStreetMap, Nominatim |
| Testing | PHPUnit |

## Backend Engineering & Implementation

The application follows Laravel's MVC architecture, with structured controllers, Eloquent models, database migrations, middleware, routes, Blade templates, and email classes.

Major backend implementation areas include:

- **Relational E-Commerce Architecture:** Designed and implemented data relationships for products, variations, categories, collections, tags, colors, bundles, carts, orders, customers, and customizable bangle boxes.
- **Cart & Customer Management:** Implemented guest and authenticated shopping carts, session-to-account cart merging, customer authentication, profile management, and account workflows.
- **Pricing & Rewards:** Developed member-specific pricing, bundle reward allocation, free-shipping incentives, and checkout total calculations.
- **Payment Processing:** Integrated Stripe and PayPal checkout workflows, including Stripe customer management, saved cards, payment intents, and payment records.
- **Gift Card Management:** Implemented gift card generation, email delivery, balance validation, redemption tracking, and remaining-balance calculations.
- **Shipping Integration:** Integrated shipping rate retrieval and shipping label purchasing through the Stallion Express API.
- **Administration:** Developed management workflows for product catalogs, customers, orders, website content, and fulfillment operations.

## Project Highlights

- Full-stack Laravel e-commerce implementation.
- Multiple checkout options through Stripe and PayPal.
- Guest-to-registered customer cart conversion.
- Custom product configuration and bundle-building workflows.
- Integrated gift cards, rewards, and member-specific pricing.
- External shipping API integration with label generation.
- Dedicated administrative workflows for e-commerce operations.

## Testing

PHPUnit is used as the project's testing framework.

---

**Project:** Banglz – Jewelry & Bangle E-Commerce Platform  
**Backend Framework:** Laravel 10  
**Database:** MySQL