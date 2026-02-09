# halluu_revisited
# 📦 Functional Requirements & Story Point Estimation

**Customer-to-Customer E-Commerce Web Application**

This document outlines the core functional requirements for the platform
along with their corresponding story point estimations.

------------------------------------------------------------------------

## 1. User Authentication and Authorization (4 Story Points)

Implementation of secure user authentication and authorization
mechanisms.

-   Email/password login
-   Third-party authentication (Google, Facebook)
-   Role-based access control (Buyer / Seller / Admin)

**Rationale:**\
Third-party authentication reduces implementation complexity, making
this feature relatively lightweight.

------------------------------------------------------------------------

## 2. User Profiles and Information Management (6 Story Points)

Allows users to manage personal and account information.

-   Profile creation and updates
-   Secure storage of user data
-   Buyer/Seller customization options

**Rationale:**\
Requires secure handling of sensitive data and flexible profile
management capabilities.

------------------------------------------------------------------------

## 3. Item Advertisement and Media Uploads (8 Story Points)

Enables users to create listings and upload media.

-   Item creation and editing
-   Image/media uploads
-   Backend media storage and optimization
-   Scalability considerations

**Rationale:**\
Media handling and scalable storage increase technical complexity.

------------------------------------------------------------------------

## 4. Search Functionality with Filters and Sorting (10 Story Points)

Advanced search capabilities for listings.

-   Keyword-based search
-   Dynamic filtering (price, category, location, etc.)
-   Sorting options (price, newest, popularity)

**Rationale:**\
Robust search logic and optimized querying require careful backend
design.

------------------------------------------------------------------------

## 5. Notification System and Wishlist (4 Story Points)

User engagement features.

-   Real-time notifications
-   Wishlist functionality
-   Integration with push services (e.g., Firebase Cloud Messaging)

**Rationale:**\
Leverages existing services, keeping complexity moderate.

------------------------------------------------------------------------

## 6. Moderation and Reporting Mechanism (4 Story Points)

Tools for maintaining platform integrity.

-   Reporting system for listings/users
-   Backend workflows for handling flagged content
-   Basic moderation controls

**Rationale:**\
Straightforward implementation but critical for platform safety.

------------------------------------------------------------------------

## 7. Admin Dashboard for Platform Management (10 Story Points)

Administrative tools for managing the platform.

-   Analytics overview
-   User management
-   Listing moderation
-   Ad management controls

**Rationale:**\
Dashboards typically involve multiple integrations and complex
workflows.

------------------------------------------------------------------------

## 8. Ad Integration for Monetization (7 Story Points)

Monetization through advertising.

-   Integration with ad platforms (e.g., Google AdSense)
-   Optional custom ad logic
-   Placement and tracking

**Rationale:**\
Complexity varies depending on integration depth and customization
level.

------------------------------------------------------------------------

## 9. Item Categorization (6 Story Points)

Organizing listings into structured categories.

-   Backend categorization logic
-   Database organization
-   Efficient querying support

**Rationale:**\
Requires proper data modeling for scalability and search efficiency.
