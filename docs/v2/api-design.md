# NCD Web Application v1.0: Hybrid CMS Content Platform - API Design

## 1. Introduction

This document outlines the API design principles and structure for the NCD Web Application v1.0, focusing on a robust, scalable, and secure ASP.NET Core Web API backend. The API will serve as the central communication layer for both the public-facing Next.js frontend and the Next.js Admin CMS, facilitating all data operations and business logic execution.

## 2. API Design Principles

Our API design adheres to the following principles to ensure maintainability, extensibility, and ease of consumption:

*   **RESTful Architecture**: Utilize standard HTTP methods (GET, POST, PUT, DELETE) for resource manipulation, ensuring predictable and stateless interactions.
*   **API First**: Design APIs before implementing frontend components, ensuring a clear contract between frontend and backend.
*   **Modular Design**: Organize API endpoints logically based on core modules, promoting separation of concerns and easier management.
*   **Scalable Architecture**: Implement stateless services and leverage caching mechanisms where appropriate to support high traffic and future growth.
*   **Security**: Employ JWT for authentication, refresh tokens for session management, and RBAC for fine-grained authorization on all sensitive endpoints.
*   **Version Control**: Implement API versioning to allow for backward compatibility and smooth transitions during updates.
*   **Clear Documentation**: Provide comprehensive API documentation (e.g., OpenAPI/Swagger) to facilitate integration and development.
*   **Auditability**: Ensure that all critical actions performed through the API are logged for auditing and traceability.

## 3. API Structure and Endpoints (Conceptual)

The API will be structured around the core modules identified for the NCD platform. Below is a conceptual overview of the main endpoint groups and their functionalities.

### 3.1. Authentication & Authorization

*   `/api/v1/auth/login`: User login, returns JWT and refresh token.
*   `/api/v1/auth/refresh`: Refresh access token using refresh token.
*   `/api/v1/auth/logout`: Invalidate refresh token.
*   `/api/v1/users`: User management (CRUD operations, role assignment) - Admin only.
*   `/api/v1/roles`: Role management (CRUD operations) - Admin only.

### 3.2. CMS Core

*   `/api/v1/content-types`: Manage content types (e.g., Page, Article, Gallery).
*   `/api/v1/content/{contentTypeId}`: Generic endpoint for content items (CRUD).
*   `/api/v1/categories`: Manage content categories.
*   `/api/v1/tags`: Manage content tags.
*   `/api/v1/seo-metadata`: Manage SEO metadata for content.
*   `/api/v1/version-history/{contentId}`: Retrieve content version history.
*   `/api/v1/publish-schedules`: Manage content publish schedules.

### 3.3. Template Management

*   `/api/v1/templates/{type}`: Manage templates for different content types (e.g., page, article, course).

### 3.4. Course Management

*   `/api/v1/courses`: Manage courses (CRUD).
*   `/api/v1/course-categories`: Manage course categories.
*   `/api/v1/courses/{courseId}/lessons`: Manage lessons within a course.
*   `/api/v1/courses/{courseId}/materials`: Manage course materials.
*   `/api/v1/courses/{courseId}/assignments`: Manage assignments.
*   `/api/v1/enrollments`: Manage course enrollments.
*   `/api/v1/progress`: Track user progress in courses.
*   `/api/v1/evaluations`: Manage course evaluations.

### 3.5. Webinar Management

*   `/api/v1/webinars`: Manage webinars (CRUD).
*   `/api/v1/webinars/{webinarId}/speakers`: Manage speakers for a webinar.
*   `/api/v1/webinars/{webinarId}/registrations`: Manage webinar registrations.
*   `/api/v1/webinars/{webinarId}/attendance`: Track webinar attendance.

### 3.6. Research Management

*   `/api/v1/research`: Manage research projects (CRUD).
*   `/api/v1/research-categories`: Manage research categories.
*   `/api/v1/research/{researchId}/authors`: Manage authors for research.
*   `/api/v1/research/{researchId}/publications`: Manage publications for research.

### 3.7. Member Management

*   `/api/v1/members`: Manage member profiles (CRUD).
*   `/api/v1/members/{memberId}/course-history`: Retrieve member's course history.
*   `/api/v1/members/{memberId}/webinar-history`: Retrieve member's webinar history.
*   `/api/v1/members/{memberId}/certificate-history`: Retrieve member's certificate history.
*   `/api/v1/members/{memberId}/payment-evidence`: Manage payment evidence.

### 3.8. Quiz & Assessment

*   `/api/v1/quizzes`: Manage quizzes (CRUD).
*   `/api/v1/question-banks`: Manage question banks.
*   `/api/v1/quizzes/{quizId}/questions`: Manage questions for a quiz.
*   `/api/v1/quiz-attempts`: Manage quiz attempts.

### 3.9. Certificate Management

*   `/api/v1/certificates`: Manage certificates (CRUD).
*   `/api/v1/certificate-templates`: Manage certificate templates.
*   `/api/v1/certificates/{certificateId}/generate-pdf`: Generate certificate PDF.
*   `/api/v1/certificates/{certificateNumber}/verify`: Public certificate verification.

### 3.10. Workflow & Export

*   `/api/v1/workflow/{contentId}/transition`: Transition content through workflow states.
*   `/api/v1/export/{type}`: Generic export endpoint (e.g., PDF, Excel).

### 3.11. Search

*   `/api/v1/search`: Perform full-text search with category/tag filters.

## 4. Error Handling

API responses will include standardized error structures with appropriate HTTP status codes to indicate success, client errors, or server errors. Detailed error messages will be provided for debugging purposes in development environments, while generic messages will be used in production.

## 5. Security Considerations

All API endpoints will be secured using JWT-based authentication. Role-Based Access Control (RBAC) will be enforced at the API level to ensure that users can only access resources and perform actions for which they have explicit permissions. Input validation will be performed on all incoming requests to prevent common vulnerabilities such as SQL injection and cross-site scripting (XSS).
