# Prompt Record for Data Model Generation

## 1. ERD-to-Prisma Database Migration & Schema Design Review (PostgreSQL)

```markdown
You are a Senior Database Architect, PostgreSQL expert, and Prisma ORM specialist.

Your task is to help me complete a database migration exercise for an AI Master's degree project.

## Context

I have an existing codebase from this repository:

https://github.com/LIDR-academy/AI4Devs-db-2604

The current project already contains a PostgreSQL database schema and Prisma models.

I need to extend the existing database to support a complete hiring and interview workflow based on the following ERD:

```
erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }

     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
 
```

## Objectives

1. Analyze the ERD.
2. Identify all entities, attributes, relationships, cardinalities, and constraints.
3. Compare the ERD against the existing Prisma schema.
4. Determine:
   - Which entities already exist.
   - Which entities must be added.
   - Which entities must be modified.
   - Which relationships must be updated.
5. Apply database normalization best practices.
6. Propose indexes that would improve query performance.
7. Follow PostgreSQL and Prisma best practices.
8. Generate the complete updated Prisma schema.
9. Generate the SQL migration required to apply the changes.
10. Explain every design decision.

## Requirements

### Database Design

- Use proper primary keys.
- Use foreign key constraints.
- Add indexes where appropriate.
- Avoid duplicated data.
- Ensure at least Third Normal Form (3NF) where reasonable.
- Validate cardinalities from the ERD.
- Identify fields that should be unique.
- Recommend enum types when appropriate.

### Prisma

Generate valid Prisma schema definitions including:

- models
- relations
- indexes
- unique constraints
- optional fields
- cascading behaviors where appropriate

### SQL Migration

Generate PostgreSQL-compatible migration SQL including:

- CREATE TABLE
- ALTER TABLE
- FOREIGN KEY constraints
- INDEX creation
- UNIQUE constraints

### Output Format

Provide the response in the following sections:

# 1. ERD Analysis

Detailed explanation of entities and relationships.

# 2. Database Improvements

Normalization recommendations, indexes, enums, and constraints.

# 3. Prisma Schema

Complete Prisma schema code.

# 4. SQL Migration

Complete PostgreSQL migration script.

# 5. Validation Checklist

A checklist that I can use in PGAdmin to verify that everything was created correctly.

# 6. Potential Issues

List possible implementation risks or ambiguities found in the ERD.
```

## 2. PostgreSQL Prisma Schema Critical Review & Migration Risk Analysis

```markdown
Act as a Senior PostgreSQL reviewer.

Review your own proposed solution critically.

Identify:

1. Assumptions that are not explicitly present in the ERD.
2. Constraints that could cause migration failures.
3. Potential violations of normalization principles.
4. Missing indexes.
5. Missing CHECK constraints.
6. Prisma-specific issues.
7. PostgreSQL-specific issues.
8. Whether every relation exactly matches the ERD cardinalities.

For each issue:
- Severity (High/Medium/Low)
- Explanation
- Recommended fix

Do not generate code yet.
```

## 3. Pre-Migration Architecture Review: Prisma Schema, Migrations & ERD Alignment Analysis

```markdown
Analyze the entire backend/prisma folder before proposing any solution.

Review:
- schema.prisma
- all migration files
- migration history

Then perform a gap analysis against the following ERD:

```
erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }

     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
 
```

Do not generate code immediately.

First:
1. Explain what already exists.
2. Explain what must be added.
3. Explain migration risks.
4. Explain Prisma-specific concerns.

Wait for confirmation before generating the final schema and migration.
```

## 4. Controlled Prisma Migration Generation (Post-Analysis Final Step)

```markdown
Based on the completed analysis, generate the final solution.

Requirements:

1. Generate the complete schema.prisma.
2. Preserve existing models:
   - Candidate
   - Education
   - WorkExperience
   - Resume

3. Add:
   - Company
   - Employee
   - Position
   - InterviewFlow
   - InterviewStep
   - InterviewType
   - Application
   - Interview

4. Add:
   Candidate {
       applications Application[]
   }

5. Use Prisma enums for:
   - PositionStatus
   - ApplicationStatus
   - EmploymentType
   - InterviewResult

6. Follow the ERD exactly for relationships.

7. Keep Position ↔ InterviewFlow as 1:1.

8. Make Employee.email unique.

9. Make InterviewType.name unique.

10. Add indexes for:
    - every foreign key
    - Education.candidateId
    - WorkExperience.candidateId
    - Resume.candidateId

11. Do NOT add:
    @@unique([applicationId, interviewStepId])

12. Generate PostgreSQL migration SQL.

13. Include PostgreSQL CHECK constraints:

salaryMin <= salaryMax

score BETWEEN 0 AND 100

orderIndex > 0

14. Explain any SQL that Prisma cannot generate automatically.

Output:

# Final Prisma Schema

# Migration SQL

# Additional Manual SQL (CHECK constraints)

# Validation Checklist
```