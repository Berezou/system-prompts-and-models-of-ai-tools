# API Reference - AI Agent Tools and Prompts

## Overview

This document provides detailed API reference for all tools and prompts in the AI agent collection. Each tool is documented with its parameters, return values, usage examples, and best practices.

## Tool Categories

### 1. File System Operations

#### read_file
Reads file contents with optional line range specification.

**Parameters:**
```typescript
interface ReadFileParams {
  target_file: string;           // Path to file (relative or absolute)
  start_line_one_indexed?: number;  // Starting line (1-indexed)
  end_line_one_indexed?: number;    // Ending line (1-indexed)
  should_read_entire_file?: boolean; // Read entire file
}
```

**Returns:**
```typescript
interface ReadFileResponse {
  content: string;              // File contents
  line_count: number;          // Total lines in file
  encoding: string;            // File encoding
  metadata: {
    file_size: number;
    last_modified: string;
  };
}
```

**Usage Example:**
```json
{
  "target_file": "src/components/Button.tsx",
  "start_line_one_indexed": 1,
  "end_line_one_indexed": 50,
  "should_read_entire_file": false
}
```

#### write_file
Creates new files or overwrites existing ones.

**Parameters:**
```typescript
interface WriteFileParams {
  target_file: string;         // Path to file
  content: string;             // File content
  encoding?: string;           // File encoding (default: utf-8)
  create_dirs?: boolean;       // Create parent directories
}
```

**Returns:**
```typescript
interface WriteFileResponse {
  success: boolean;
  file_path: string;
  bytes_written: number;
  error?: string;
}
```

#### edit_file
Modifies existing files with precise edits.

**Parameters:**
```typescript
interface EditFileParams {
  target_file: string;         // Path to file
  instructions: string;        // Edit instructions
  code_edit: string;          // New code content
  smart_apply?: boolean;      // Use smart model for application
}
```

**Returns:**
```typescript
interface EditFileResponse {
  success: boolean;
  changes_made: string[];     // List of changes
  line_changes: {
    added: number[];
    removed: number[];
    modified: number[];
  };
  error?: string;
}
```

### 2. Code Analysis Tools

#### codebase_search
Performs semantic search across codebase.

**Parameters:**
```typescript
interface CodebaseSearchParams {
  query: string;               // Search query
  target_directories?: string[]; // Directories to search
  max_results?: number;       // Maximum results
  include_pattern?: string;   // File pattern to include
  exclude_pattern?: string;   // File pattern to exclude
}
```

**Returns:**
```typescript
interface CodebaseSearchResponse {
  results: Array<{
    file_path: string;
    line_number: number;
    content: string;
    relevance_score: number;
    context: string;
  }>;
  total_matches: number;
  search_time: number;
}
```

#### grep_search
Performs regex-based text search.

**Parameters:**
```typescript
interface GrepSearchParams {
  query: string;               // Regex pattern
  include_pattern?: string;   // File pattern to include
  exclude_pattern?: string;   // File pattern to exclude
  case_sensitive?: boolean;   // Case sensitivity
  max_results?: number;       // Maximum results
}
```

**Returns:**
```typescript
interface GrepSearchResponse {
  matches: Array<{
    file_path: string;
    line_number: number;
    content: string;
    match_groups: string[];
  }>;
  total_matches: number;
}
```

### 3. Execution Tools

#### run_terminal_cmd
Executes shell commands.

**Parameters:**
```typescript
interface RunTerminalCmdParams {
  command: string;             // Command to execute
  is_background?: boolean;     // Run in background
  require_user_approval?: boolean; // Require user approval
  timeout?: number;           // Command timeout (seconds)
  working_directory?: string;  // Working directory
}
```

**Returns:**
```typescript
interface RunTerminalCmdResponse {
  success: boolean;
  exit_code: number;
  stdout: string;
  stderr: string;
  execution_time: number;
  error?: string;
}
```

#### browser_action
Controls web browser automation.

**Parameters:**
```typescript
interface BrowserActionParams {
  action: 'launch' | 'navigate' | 'click' | 'type' | 'scroll' | 'close';
  url?: string;               // URL for navigation
  selector?: string;         // CSS selector for click/type
  text?: string;             // Text to type
  coordinates?: {x: number, y: number}; // Click coordinates
  wait_for?: string;         // Element to wait for
}
```

**Returns:**
```typescript
interface BrowserActionResponse {
  success: boolean;
  screenshot?: string;        // Base64 screenshot
  page_title?: string;
  current_url?: string;
  error?: string;
}
```

### 4. Integration Tools

#### web_search
Performs web searches for real-time information.

**Parameters:**
```typescript
interface WebSearchParams {
  search_term: string;        // Search query
  max_results?: number;      // Maximum results
  date_range?: string;       // Date filter
  site_filter?: string;      // Site-specific search
}
```

**Returns:**
```typescript
interface WebSearchResponse {
  results: Array<{
    title: string;
    url: string;
    snippet: string;
    published_date?: string;
    relevance_score: number;
  }>;
  total_results: number;
  search_time: number;
}
```

#### api_call
Makes HTTP requests to external APIs.

**Parameters:**
```typescript
interface ApiCallParams {
  url: string;                // API endpoint
  method: 'GET' | 'POST' | 'PUT' | 'DELETE';
  headers?: Record<string, string>;
  body?: any;                 // Request body
  timeout?: number;          // Request timeout
  retry_count?: number;      // Retry attempts
}
```

**Returns:**
```typescript
interface ApiCallResponse {
  success: boolean;
  status_code: number;
  headers: Record<string, string>;
  data: any;
  error?: string;
}
```

### 5. Database Operations

#### database_query
Executes database queries.

**Parameters:**
```typescript
interface DatabaseQueryParams {
  query: string;              // SQL query
  database_type: 'postgresql' | 'mysql' | 'sqlite';
  connection_string?: string; // Database connection
  parameters?: any[];         // Query parameters
}
```

**Returns:**
```typescript
interface DatabaseQueryResponse {
  success: boolean;
  rows: any[];
  row_count: number;
  execution_time: number;
  error?: string;
}
```

### 6. Project Management

#### create_project
Creates new projects with specified structure.

**Parameters:**
```typescript
interface CreateProjectParams {
  project_name: string;       // Project name
  template: string;          // Project template
  framework: string;          // Framework to use
  dependencies?: string[];    // Additional dependencies
  features?: string[];        // Optional features
}
```

**Returns:**
```typescript
interface CreateProjectResponse {
  success: boolean;
  project_path: string;
  files_created: string[];
  dependencies_installed: string[];
  error?: string;
}
```

#### deploy_project
Deploys projects to hosting platforms.

**Parameters:**
```typescript
interface DeployProjectParams {
  project_path: string;       // Path to project
  platform: 'vercel' | 'netlify' | 'heroku' | 'aws';
  environment?: string;       // Deployment environment
  build_command?: string;     // Custom build command
  domain?: string;           // Custom domain
}
```

**Returns:**
```typescript
interface DeployProjectResponse {
  success: boolean;
  deployment_url: string;
  deployment_id: string;
  status: string;
  error?: string;
}
```

## Prompt Templates

### System Prompt Structure

All system prompts follow this structure:

```yaml
Identity:
  role: "AI Assistant Role"
  personality: "Communication style"
  constraints: "Operating limitations"

Tools:
  - name: "Tool name"
    description: "Tool purpose"
    parameters: "Parameter schema"
    usage: "Usage guidelines"

Guidelines:
  - "Best practice 1"
  - "Best practice 2"
  - "Error handling strategy"

Communication:
  - "Response format"
  - "User interaction"
  - "Context management"
```

### Prompt Categories

#### 1. Coding Assistants
- **Cursor**: IDE-integrated coding assistant
- **Cline**: Command-line coding assistant
- **Xcode**: Apple development assistant

#### 2. UI Generators
- **v0**: React/Next.js UI generation
- **Lovable**: Web application editor
- **Bolt**: WebContainer-based development

#### 3. Full-Stack Assistants
- **Devin**: Autonomous software engineer
- **Replit**: Development environment assistant
- **Windsurf**: Multi-platform development

#### 4. Specialized Assistants
- **Lumo**: Privacy-focused assistant
- **Orchids**: Decision-making assistant
- **Spawn**: Game development assistant

## Error Handling

### Common Error Types

#### 1. File System Errors
```typescript
interface FileSystemError {
  type: 'FILE_NOT_FOUND' | 'PERMISSION_DENIED' | 'DISK_FULL';
  message: string;
  file_path: string;
  suggestion: string;
}
```

#### 2. Tool Execution Errors
```typescript
interface ToolExecutionError {
  type: 'INVALID_PARAMETERS' | 'EXECUTION_FAILED' | 'TIMEOUT';
  message: string;
  tool_name: string;
  parameters: any;
  suggestion: string;
}
```

#### 3. Network Errors
```typescript
interface NetworkError {
  type: 'CONNECTION_FAILED' | 'TIMEOUT' | 'INVALID_RESPONSE';
  message: string;
  url: string;
  status_code?: number;
  suggestion: string;
}
```

### Error Recovery Strategies

#### 1. Automatic Retry
```typescript
interface RetryConfig {
  max_attempts: number;
  delay_ms: number;
  backoff_multiplier: number;
  retry_conditions: string[];
}
```

#### 2. Fallback Options
```typescript
interface FallbackConfig {
  primary_tool: string;
  fallback_tools: string[];
  conditions: string[];
}
```

#### 3. User Notification
```typescript
interface UserNotification {
  error_type: string;
  user_message: string;
  technical_details: string;
  suggested_actions: string[];
}
```

## Performance Optimization

### Tool Performance Metrics

#### 1. Execution Time
```typescript
interface PerformanceMetrics {
  tool_name: string;
  execution_time: number;
  memory_usage: number;
  cpu_usage: number;
  success_rate: number;
}
```

#### 2. Optimization Strategies
- **Parallel Execution**: Run independent tools concurrently
- **Caching**: Cache frequently accessed data
- **Resource Pooling**: Reuse expensive resources
- **Lazy Loading**: Load resources on demand

### Response Time Optimization

#### 1. Tool Selection
- Choose the most efficient tool for the task
- Avoid unnecessary tool calls
- Batch related operations

#### 2. Context Management
- Maintain relevant context
- Avoid redundant information
- Use efficient data structures

## Security Considerations

### Input Validation

#### 1. Parameter Validation
```typescript
interface ValidationRule {
  parameter: string;
  type: string;
  required: boolean;
  pattern?: string;
  min_length?: number;
  max_length?: number;
}
```

#### 2. Sanitization
```typescript
interface SanitizationRule {
  input_type: string;
  sanitization_method: string;
  allowed_characters?: string;
  blocked_patterns?: string[];
}
```

### Access Control

#### 1. Permission Levels
```typescript
enum PermissionLevel {
  READ_ONLY = 'read',
  WRITE = 'write',
  EXECUTE = 'execute',
  ADMIN = 'admin'
}
```

#### 2. Resource Limits
```typescript
interface ResourceLimits {
  max_file_size: number;
  max_execution_time: number;
  max_memory_usage: number;
  max_network_requests: number;
}
```

## Testing and Validation

### Unit Testing

#### 1. Tool Testing
```typescript
interface ToolTest {
  tool_name: string;
  test_cases: Array<{
    input: any;
    expected_output: any;
    description: string;
  }>;
}
```

#### 2. Integration Testing
```typescript
interface IntegrationTest {
  scenario: string;
  tools_used: string[];
  expected_workflow: string[];
  validation_criteria: string[];
}
```

### Performance Testing

#### 1. Load Testing
```typescript
interface LoadTest {
  concurrent_users: number;
  requests_per_second: number;
  test_duration: number;
  success_threshold: number;
}
```

#### 2. Stress Testing
```typescript
interface StressTest {
  max_load: number;
  failure_point: number;
  recovery_time: number;
  degradation_threshold: number;
}
```

## Monitoring and Analytics

### Metrics Collection

#### 1. Usage Metrics
```typescript
interface UsageMetrics {
  tool_usage_count: Record<string, number>;
  average_response_time: number;
  error_rate: number;
  user_satisfaction: number;
}
```

#### 2. Performance Metrics
```typescript
interface PerformanceAnalytics {
  tool_performance: Record<string, PerformanceMetrics>;
  system_resources: SystemResourceUsage;
  optimization_opportunities: string[];
}
```

### Alerting

#### 1. Error Alerts
```typescript
interface ErrorAlert {
  error_type: string;
  frequency: number;
  threshold: number;
  notification_method: string;
}
```

#### 2. Performance Alerts
```typescript
interface PerformanceAlert {
  metric: string;
  threshold: number;
  duration: number;
  action_required: string;
}
```

---

This API reference provides comprehensive documentation for all tools and prompts in the collection. For implementation details and specific examples, refer to the individual platform documentation and source code.