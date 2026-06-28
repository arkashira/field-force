```markdown
# tech-spec.md

## Stack
- **Language**: Python (backend), JavaScript/TypeScript (frontend)
- **Framework**: FastAPI (backend), React (frontend)
- **Runtime**: Docker containers for backend, Node.js for frontend
- **Database**: PostgreSQL (relational data), Redis (caching)
- **Search**: Elasticsearch (for job and rep search)
- **Authentication**: OAuth 2.0 with JWT

## Hosting
- **Platform**: AWS (free tier initially)
  - **EC2**: t2.micro instances for backend
  - **S3**: For static frontend hosting
  - **RDS**: PostgreSQL database
  - **ElastiCache**: Redis for caching
  - **Elasticsearch Service**: For search functionality
  - **IAM**: For managing user permissions and access

## Data Model
### Tables/Collections
1. **Users**
   - `user_id` (UUID)
   - `username` (String)
   - `email` (String)
   - `password_hash` (String)
   - `role` (String: "admin", "manager", "rep")
   - `created_at` (Timestamp)
   - `updated_at` (Timestamp)

2. **Jobs**
   - `job_id` (UUID)
   - `user_id` (UUID, ForeignKey)
   - `title` (String)
   - `description` (Text)
   - `status` (String: "pending", "in_progress", "completed", "cancelled")
   - `due_date` (DateTime)
   - `created_at` (Timestamp)
   - `updated_at` (Timestamp)

3. **Reps**
   - `rep_id` (UUID)
   - `user_id` (UUID, ForeignKey)
   - `name` (String)
   - `contact_info` (String)
   - `created_at` (Timestamp)
   - `updated_at` (Timestamp)

4. **CustomerInteractions**
   - `interaction_id` (UUID)
   - `job_id` (UUID, ForeignKey)
   - `rep_id` (UUID, ForeignKey)
   - `notes` (Text)
   - `created_at` (Timestamp)
   - `updated_at` (Timestamp)

## API Surface
1. **POST /api/users/register**
   - Purpose: Register a new user

2. **POST /api/users/login**
   - Purpose: Authenticate a user and return a JWT token

3. **GET /api/jobs**
   - Purpose: Retrieve a list of jobs

4. **POST /api/jobs**
   - Purpose: Create a new job

5. **GET /api/jobs/{job_id}**
   - Purpose: Retrieve details of a specific job

6. **PUT /api/jobs/{job_id}**
   - Purpose: Update a job

7. **GET /api/reps**
   - Purpose: Retrieve a list of reps

8. **POST /api/reps**
   - Purpose: Create a new rep

9. **GET /api/reps/{rep_id}**
   - Purpose: Retrieve details of a specific rep

10. **POST /api/interactions**
    - Purpose: Create a new customer interaction

## Security Model
- **Authentication**: OAuth 2.0 with JWT tokens
- **Secrets**: Environment variables for sensitive data (API keys, database credentials)
- **IAM**: AWS IAM roles for managing access to AWS services
- **Data Encryption**: TLS for data in transit, encryption for data at rest

## Observability
- **Logs**: AWS CloudWatch for logging
- **Metrics**: Prometheus for metrics collection, Grafana for visualization
- **Traces**: AWS X-Ray for distributed tracing

## Build/CI
- **CI/CD Pipeline**: GitHub Actions
  - **Build**: Docker images for backend and frontend
  - **Test**: Unit and integration tests
  - **Deploy**: Automated deployment to AWS
- **Version Control**: GitHub
- **Dependency Management**: pip (Python), npm (JavaScript)
```