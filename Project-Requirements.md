# Functional Requirements

## 1. Overview

- The recruitment system supports two types of users:
  - Applicants
  - Recruiters
- The system provides functionality for:
  - Registering job applications
  - Administering applications
- The system is accessed through a web-based interface.

## 2. User Management and Authentication

- Applicants can create an account by providing:
  - First name
  - Last name
  - Email address
  - Person number
  - Username
  - Password
- Applicants and recruiters can log in using a username and password.
- The system validates required fields during registration and login.
- Appropriate error messages are displayed when validation or authentication fails.
- Only authenticated users can access protected system functionality.

## 3. Application Registration (Applicants)

- Registered and logged-in applicants can submit a job application.
- A job application consists of:
  - Personal information:
    - First name
    - Last name
    - Person number
    - Email address
  - Competence profiles:
    - Area of expertise
    - Years of experience
  - Availability periods:
    - Time periods when the applicant can work
- Applicants may:
  - Add multiple competence profiles
  - Add multiple availability periods
  - Review all entered information before submission.
- Applicants apply to work at the company in general, not for a specific position.
- The system displays a confirmation message after a successful application submission.

## 4. Application Administration (Recruiters)

- Recruiters can list all existing job applications.
- For each application, the system displays:
  - Applicant’s full name
  - Application status:
    - Accepted
    - Rejected
    - Unhandled
- Recruiters can:
  - View detailed information for a selected application
  - Change the status of an application
- If an application is being modified concurrently by another user:
  - The update is aborted
  - The recruiter is informed of the reason.

## 5. Sorting and Viewing Applications

- Recruiters can sort applications according to different attributes.
- Recruiters can navigate between:
  - A list view of all applications
  - A detailed view of a selected application.

## 6. Internationalization (Future Functionality)

- The online application form shall support:
  - Multiple languages.

## 7. Mobile Application Support (Future Functionality)

- The system shall support the future development of a mobile application for recruiters.
- The mobile application shall:
  - Operate in parallel with the browser-based client.




# Non-functional Requirements (Requirements that do not concern **what** the program should do, but **how** it should work)

## 1. Usability

- The system shall be usable through modern web browsers:
  - Chrome
  - Firefox
  - Edge
  - Safari

## 2. Security

- User passwords shall be stored securely using hashing.
- Access to system functionality shall be restricted based on login and user roles (applicant or recruiter).
- The system shall prevent unauthorized access to job applications and personal data.

## 3. Packing

- Web app should be available and deployed on cloud service.
- System should log all major system events.
- Source code should be easily interpreted by developers outside of the development team.

## 4. Logging
- The system should log all major system events.
- The logging should be performed by the application itself, not only by frameworks.

## 5. Performance
- The system needs to be able to handle up to 15 000 applications in the span of a two week period (client demand).
- The system needs to be horizontally scalable.
- The system needs to feel acceptably responsive in terms of visual feedback and response times to input and requests.