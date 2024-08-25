## Technical Document for Galary Space Application.

### Overview

This Rails application is designed for managing multimedia content, including albums, photos, and videos. It incorporates user authentication and authorization mechanisms and utilizes cloud storage solutions for media files.

### Entity Relationship Diagram for Associated Tables.
![Untitled](https://github.com/user-attachments/assets/b10e5e46-ba2a-4cc4-8926-b3aba03a0e93)


### Gems and Libraries

1. **Devise**: 
   - **Purpose**: Handles user authentication and authorization.
   - **Features**: Sign up, login, password recovery, and user management.

2. **Google SSO**:
   - **Purpose**: Provides Single Sign-On (SSO) functionality through Google accounts.
   - **Integration**: Users can log in using their Google credentials.

3. **Active Storage**:
   - **Purpose**: Facilitates file uploads and attachment management.
   - **Features**: Manages photos and videos attached to albums.

4. **Aws-sdk-s3**:
   - **Purpose**: Interfaces with Amazon S3 for storing media files.
   - **Features**: Handles uploading and retrieving photos and videos from S3 buckets.

### Database

- **MySQL**:
  - **Purpose**: Serves as the relational database for storing user data, album information, and metadata related to photos and videos.

### Storage

- **Amazon S3**:
  - **Purpose**: Used for storing photos and videos uploaded by users.
  - **Integration**: Integrated with Active Storage for managing cloud-based file storage.

### Features

- **Authentication**:
  - Managed by Devise, allowing users to sign up, log in, and manage their accounts.
  - Google SSO integration for alternative login methods.

- **CRUD Operations**:
  - **Albums**: Create, Read, Update, and Delete album entities.
  - **Photos & Videos**: Manage multimedia content within albums, including uploading, viewing, and deleting.

- **Sharing**:
  - Users can share albums and media with other users, controlling access and permissions.

### Summary

The application leverages Devise for robust authentication and authorization, integrates Google SSO for convenience, and uses Active Storage with Amazon S3 for efficient media handling. MySQL serves as the backend database, supporting the application’s data needs.
