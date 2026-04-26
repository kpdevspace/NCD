# NCD Web Application v1.0: Hybrid CMS Content Platform - Data Model

## 1. Introduction

This document presents the data model for the NCD Web Application v1.0, utilizing PostgreSQL as the primary relational database. The data model is designed to support the complex relationships and data structures required for a comprehensive Hybrid CMS Content Platform, encompassing content management, learning, member services, and administrative functions.

## 2. Core Entities and Relationships

The data model is structured around several core entities, each representing a key component of the platform. The relationships between these entities are carefully defined to ensure data integrity and efficient querying.

### 2.1. User and Role Management

*   **Users**: Stores user account information, including authentication details and profile data.
*   **Roles**: Defines the various roles within the system (e.g., Admin, Editor, Member).
*   **UserRoles**: A junction table linking users to their assigned roles, supporting Role-Based Access Control (RBAC).

### 2.2. CMS Core

*   **ContentTypes**: Defines the types of content available (e.g., Page, Article, Gallery).
*   **ContentItems**: The central entity for all content, storing common attributes like title, slug, and status.
*   **ContentVersions**: Stores the version history for content items, allowing for tracking changes and reverting to previous versions.
*   **Categories**: Hierarchical categorization for content items.
*   **Tags**: Non-hierarchical keywords for content items.
*   **ContentCategories**: Junction table linking content items to categories.
*   **ContentTags**: Junction table linking content items to tags.
*   **SeoMetadata**: Stores SEO-specific data for content items.

### 2.3. Course Management

*   **Courses**: Stores details about educational courses.
*   **CourseCategories**: Categorization for courses.
*   **Lessons**: Represents individual lessons within a course.
*   **Materials**: Resources associated with lessons or courses.
*   **Assignments**: Tasks assigned to users within a course.
*   **Enrollments**: Tracks user enrollment in courses.
*   **Progress**: Records user progress through course lessons.

### 2.4. Webinar Management

*   **Webinars**: Stores details about webinars.
*   **Speakers**: Information about webinar speakers.
*   **WebinarSpeakers**: Junction table linking webinars to speakers.
*   **Registrations**: Tracks user registration for webinars.
*   **Attendance**: Records user attendance at webinars.

### 2.5. Research Management

*   **ResearchProjects**: Stores details about research projects.
*   **ResearchCategories**: Categorization for research projects.
*   **Authors**: Information about research authors.
*   **ResearchAuthors**: Junction table linking research projects to authors.
*   **Publications**: Details about publications related to research projects.

### 2.6. Quiz & Assessment

*   **Quizzes**: Stores details about quizzes.
*   **QuestionBanks**: Collections of questions for quizzes.
*   **Questions**: Individual questions within a question bank.
*   **Choices**: Possible answers for questions.
*   **QuizAttempts**: Records user attempts at quizzes, including scores.

### 2.7. Certificate Management

*   **CertificateTemplates**: Defines the templates used for generating certificates.
*   **Certificates**: Stores details about issued certificates, including the unique certificate number and associated user.

## 3. Database Schema (Conceptual)

The following represents a conceptual overview of the database schema, highlighting key tables and their primary relationships.

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned_to
    CONTENT_TYPES ||--o{ CONTENT_ITEMS : defines
    CONTENT_ITEMS ||--o{ CONTENT_VERSIONS : has
    CONTENT_ITEMS ||--o{ CONTENT_CATEGORIES : belongs_to
    CATEGORIES ||--o{ CONTENT_CATEGORIES : contains
    CONTENT_ITEMS ||--o{ CONTENT_TAGS : tagged_with
    TAGS ||--o{ CONTENT_TAGS : applied_to
    CONTENT_ITEMS ||--o| SEO_METADATA : has
    COURSES ||--o{ LESSONS : contains
    COURSES ||--o{ ENROLLMENTS : has
    USERS ||--o{ ENROLLMENTS : participates_in
    WEBINARS ||--o{ REGISTRATIONS : has
    USERS ||--o{ REGISTRATIONS : registers_for
    RESEARCH_PROJECTS ||--o{ RESEARCH_AUTHORS : has
    AUTHORS ||--o{ RESEARCH_AUTHORS : contributes_to
    QUIZZES ||--o{ QUESTIONS : contains
    QUESTIONS ||--o{ CHOICES : has
    USERS ||--o{ QUIZ_ATTEMPTS : makes
    QUIZZES ||--o{ QUIZ_ATTEMPTS : receives
    CERTIFICATE_TEMPLATES ||--o{ CERTIFICATES : uses
    USERS ||--o{ CERTIFICATES : earns
```

## 4. Data Integrity and Performance

To ensure data integrity and optimal performance, the database schema will incorporate appropriate constraints, indexes, and foreign key relationships. Regular database maintenance and optimization strategies will be implemented to support the platform's growth and scalability.
