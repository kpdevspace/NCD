# NCD Web Application v1.0: Hybrid CMS Content Platform - Architecture

## 1. Introduction

This document outlines the target architecture for the NCD Web Application v1.0, transforming it into a Hybrid CMS Content Platform. The platform aims to provide a comprehensive solution for dynamic CMS content, courses, webinars, research, member management, quizzes, certificate generation, search, workflow, export functionalities, and role-based administration within a single integrated system.

## 2. Target Architecture Overview

The NCD Web Application v1.0 will adopt a modern, scalable, and maintainable architecture, leveraging a combination of established and cutting-edge technologies. The architecture is designed to support a rich user experience on the frontend, robust content management capabilities for administrators, and a powerful, secure backend API.

### 2.1. High-Level Diagram

```mermaid
graph TD
    A[Frontend Public: Next.js + Tailwind CSS] --> B(Backend API: ASP.NET Core Web API)
    C[Admin CMS: Next.js Admin] --> B
    B --> D(Database: PostgreSQL)
    B --> E(Storage: Local Object Storage)
    B --> F(Auth: JWT + Refresh Token + RBAC)
    B --> G(Workflow: Draft / Review / Publish)
    B --> H(Export: PDF / Excel / Certificate PDF)
    B --> I(Search: Full-text Search + Category/Tag Filter)
```

## 3. Architectural Components

### 3.1. Frontend Public

*   **Technology Stack**: Next.js, Tailwind CSS
*   **Description**: The public-facing website will be built using Next.js for server-side rendering (SSR) and static site generation (SSG) capabilities, ensuring optimal performance and SEO. Tailwind CSS will be used for rapid and consistent UI development.

### 3.2. Admin CMS

*   **Technology Stack**: Next.js Admin
*   **Description**: A dedicated Next.js application will serve as the administrative interface for managing all aspects of the CMS, including content, users, courses, webinars, and system configurations. This separation ensures a clear distinction between public and administrative functionalities.

### 3.3. Backend API

*   **Technology Stack**: ASP.NET Core Web API
*   **Description**: The core business logic and data access will be handled by a robust ASP.NET Core Web API. This API will serve as the central hub for all data operations, providing a secure and scalable interface for both the public frontend and the admin CMS.

### 3.4. Database

*   **Technology Stack**: PostgreSQL
*   **Description**: PostgreSQL will be used as the primary relational database for its reliability, advanced features, and strong support for complex data structures and transactions.

### 3.5. Storage

*   **Technology Stack**: Local Object Storage
*   **Description**: For efficient storage and retrieval of media files and other large assets, a local object storage solution will be implemented. This will ensure high availability and performance for digital assets.

### 3.6. Authentication and Authorization

*   **Technology Stack**: JWT (JSON Web Tokens), Refresh Token, RBAC (Role-Based Access Control)
*   **Description**: A secure authentication and authorization system will be implemented using JWTs for stateless authentication, refresh tokens for maintaining sessions, and RBAC for fine-grained control over user permissions and access to system functionalities.

### 3.7. Workflow

*   **Description**: A content workflow system will be integrated to manage the lifecycle of content from creation to publication, including states such as Draft, Review, and Publish. This ensures content quality and controlled release.

### 3.8. Export

*   **Functionality**: PDF, Excel, Certificate PDF
*   **Description**: The platform will support various export functionalities, allowing users to generate reports, data extracts, and official certificates in formats such as PDF and Excel.

### 3.9. Search

*   **Functionality**: Full-text Search, Category/Tag Filter
*   **Description**: A comprehensive search mechanism will be implemented, offering full-text search capabilities across all content types, along with filtering options based on categories and tags for improved content discoverability.
