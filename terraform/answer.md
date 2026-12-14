1. Your team accidentally deleted the state file. How do you recover?
I’d pause applies for the affected stack and confirm the backend, workspace, and state key. Deleting the state file leaves the AWS resources running, but Terraform loses the mapping between the code and those resources. I’d restore the latest known-good state from S3 version history, the remote backend’s history, or a local backup. Then I’d compare terraform state list against the actual inventory and review a fresh plan. If there’s no usable backup, I’d rebuild the mapping by importing live resources before resuming deployments. S3 backend and state recovery

2. How do you design remote state for a large team?
I’d use HCP Terraform or a centrally managed backend such as S3. I’d split state by environment, ownership, and deployment boundary. For example, production networking and application services would have separate state files and deployment roles. Each state gets encryption, version history, locking, scoped access, and one CI deployment queue. I’d document who owns each state and test that the team can restore it.

3. How do you implement state locking, and why is it critical?
I’d enable backend locking. On S3, I’d set use_lockfile = true. Locking prevents concurrent operations from overwriting each other’s state changes. I’d also serialize applies per state in CI and use -lock-timeout to wait for a busy lock. If a lock appears stale, I’d confirm the owning job has stopped before running terraform force-unlock LOCK_ID. S3 state locking · Force-unlock reference

4. How do you manage dev, staging, and prod?
I’d give each environment a small root configuration, separate state, and separate credentials. On AWS, I’d put production in a separate account. The environments call the same versioned modules with different inputs. I’d promote the tested module version from dev to staging to prod and generate a fresh plan against each environment’s actual state.

5. How do you design reusable and scalable modules?
I’d build modules around a capability, such as a VPC or an ECS service. I’d use typed inputs, sensible defaults, validation, and a small set of outputs that callers actually need. I’d pass in dependencies such as subnet IDs so the module can work across environments. Each module would have an example, tests, a versioned release, and upgrade notes when its interface changes.

6. A resource was changed manually. How do you detect and fix drift?
I’d run scheduled plans and investigate changes using the plan and cloud audit logs. terraform plan -refresh-only helps show how live resources differ from recorded state. If the manual change was authorized, I’d update the configuration to capture it. If it was accidental, I’d review and apply a normal plan to restore the declared configuration. Terraform planning modes

7. How do you import infrastructure without downtime?
I’d write the resource configuration to match the live settings, add an import block with the exact resource address and cloud ID, then review the plan. I’d proceed when it shows the intended import with zero unintended updates, replacements, or deletions. Afterward, I’d run another plan and expect no changes. This matters because an apply with an import block can also carry out changes shown in the same plan. Terraform import workflow
Debugging, scale, and delivery
8. What do you do when a plan shows unexpected changes?
I’d first check the Git commit, variable inputs, AWS identity, region, workspace, and backend. Then I’d inspect the exact resource address and attribute causing the change. Common causes include drift, a provider upgrade, changed defaults, and renaming a resource or for_each key. If the address changed, I’d use a moved block where appropriate and confirm the next plan preserves the existing resource. Terraform resource refactoring

9. How do you manage dependencies in complex infrastructure?
I’d reference resource attributes and module outputs directly so Terraform can infer the dependency graph. For example, passing module.vpc.private_subnet_ids into a service module gives Terraform the ordering it needs. I’d use depends_on for dependencies Terraform cannot infer, such as a policy that must exist before a service starts. Across separate states, I’d make the deployment order explicit in CI. Terraform depends_on reference

10. How do you optimize Terraform performance for large deployments?
I’d measure where time goes first, such as initialization, provider reads, API throttling, or lock contention. I’d cache provider downloads, reduce repeated data-source lookups, and split independently deployable components into separate states. Independent stacks can run in parallel. Within each stack, I’d tune -parallelism based on API capacity and observed throttling. Terraform parallelism option

11. How do you handle secrets securely in Terraform?
I’d give Terraform short-lived credentials and have applications retrieve their own secrets at runtime from a service such as AWS Secrets Manager. Terraform can manage the secret reference and access policy. When Terraform must handle a secret value, I’d use ephemeral values or provider-supported write-only arguments where applicable. sensitive = true redacts normal output, and the value can still be present in state or a saved plan. Terraform sensitive data guidance

12. How do you integrate Terraform with CI/CD?
On a pull request, I’d run formatting checks, validation, tests, security scans, and a speculative plan. From the merged commit, I’d generate a fresh deployment plan, run policy checks, obtain any required approval, and apply that exact saved plan. I’d use short-lived cloud credentials, protect the plan artifact, and queue deployments per state. Terraform saved plans

13. How do you implement deployment approvals?
I’d require code review for the change and a separate approval for the production plan. The reviewer should see the target account, commit, replacements, deletions, and sensitive changes such as IAM or networking updates. I’d enforce the gate in the CI platform, bind approval to the plan being applied, and require a fresh approval if the plan is regenerated.

14. How do you design a rollback strategy?
For a reversible change, I’d revert to the last known-good configuration, generate a new plan against current state, and review the impact before applying. For an application outage, shifting traffic back may restore service faster. Stateful changes need a tested recovery procedure, such as restoring a database snapshot or failing over. I’d restore Terraform state only to recover lost or damaged state, because restoring it does not undo cloud changes.

15. How do you version Terraform modules?
I’d publish modules to a registry with semantic versions and release notes. Production callers would pin a reviewed version, and an upgrade PR would show the plan and any migration steps. I’d use version constraints and commit .terraform.lock.hcl for provider selections. The module versions are controlled by the module source and version settings. Terraform dependency lock file

16. How do you enforce Terraform coding standards?
I’d make terraform fmt -check, terraform validate, linting, and security scanning required CI checks. I’d maintain shared modules for recurring patterns and use policy checks on the plan for requirements such as encryption, tagging, and public exposure. Exceptions should have an owner, a reason, and an expiration date.

17. How do you troubleshoot provider issues?
I’d identify which API call failed and check the provider version, credentials, account, region, permissions, and endpoint connectivity. terraform providers and .terraform.lock.hcl help establish which provider is in use. If I need more detail, I’d reproduce with TF_LOG_PROVIDER=DEBUG, capture the request ID, and correlate it with AWS logs. I’d redact debug output before sharing it. Terraform logging reference

18. How do you handle API rate limits?
I’d identify the throttled API and check whether concurrency is coming from one apply or several pipelines. I’d lower Terraform’s -parallelism for the affected run and stagger competing jobs. I’d use provider-supported retries with backoff and jitter for transient errors. If normal deployment demand consistently hits a quota, I’d review whether AWS can raise it. AWS SDK retry behavior
Reliability and AWS operations
19. How do you design highly available infrastructure with Terraform?
I’d start with the service’s availability target and its recovery time and data loss objectives. For a typical AWS app, I’d spread capacity across Availability Zones, use a load balancer with health checks, and choose a database setup with failover and backups. I’d expose those choices through modules and test an AZ failure or restore. I’d add multi-region recovery when the service objectives justify it.

20. How do you manage Terraform workspaces effectively?
I’d use CLI workspaces for copies of the same stack that share backend access and credentials, such as short-lived test environments. CI should explicitly select and verify the workspace before planning. For production environments that require separate access controls, I’d use separate root configurations, state, and deployment roles. Terraform CLI workspace guidance

21. How do you handle sensitive variables and secrets in pipelines?
I’d use CI workload identity, such as OIDC, to assume a short-lived AWS role scoped to the repository and deployment environment. If the job needs another secret, I’d fetch it from a secret manager at runtime. I’d protect runner access, avoid printing inputs, and restrict access to plan files and logs. Masking a pipeline variable only protects certain log output. AWS IAM OIDC federation

22. How do you test Terraform before applying?
I’d start with formatting, validation, linting, and policy checks. I’d use terraform test with plan-based assertions or mock providers to test module behavior quickly. For critical modules, I’d run integration tests in a disposable AWS account, verify the service works, and check cleanup. Before production, I’d review the actual plan for that environment. Terraform testing reference

23. How do you design a multi-account AWS setup?
I’d use AWS Organizations to separate prod, non-prod, security, logging, and shared services into accounts with clear ownership. CI would assume a scoped role per target account, and each workload would have isolated state and deployment permissions. I’d use service control policies for organization-wide guardrails and centralize audit logs. I’d keep organization-level Terraform in its own pipeline and state. AWS Organizations multi-account guidance

24. What do you do after a partial terraform apply failure?
I’d stop automatic retries, inspect the failed operation, and compare Terraform state with the cloud. Some resources may already have changed. After fixing the cause, I’d generate a new plan to see what remains. If AWS created an object and Terraform never recorded it, I’d import it after confirming its identity and ownership. I’d review the new plan before resuming the apply.

25. How do you manage large state files efficiently?
I’d split them along ownership and lifecycle boundaries, such as networking, data, and application stacks. That reduces refresh time, lock contention, and the impact of a failed apply. I’d keep cross-stack interfaces small and monitor plan duration and state size. For an existing split, I’d schedule a controlled migration and verify stable plans on both sides before reopening deployments.

26. How do you secure an S3 Terraform backend?
I’d block public access, enforce TLS, enable encryption and bucket versioning, and scope IAM permissions to each stack’s state key and lock file. I’d restrict deletion of production state and its version history to a recovery role, while permitting CI to delete its .tflock file when releasing the lock. For new setups I’d use use_lockfile = true. DynamoDB-based locking is deprecated, so I’d coordinate the move for existing pipelines. S3 backend configuration and IAM permissions

27. How do you migrate local state to a remote backend?
I’d pause deployments, back up the local state securely, and confirm the destination key belongs to the intended stack. After configuring the backend, I’d run terraform init -migrate-state. Then I’d compare the resource addresses before and after migration and review a plan from a clean checkout against the new backend. Once verified, I’d point CI at the remote backend and resume deployments. Terraform state migration

28. How do you troubleshoot a live production issue caused by Terraform?
I’d declare the incident, pause applies to the affected stack, and assess customer impact using error rate, latency, and availability. I’d correlate the apply timestamp with the approved plan, deployment logs, and CloudTrail to identify the change. Then I’d take the fastest verified action to restore service, such as shifting traffic back or reverting a security group rule. If an emergency change was made outside Terraform, I’d reconcile the code and state, review a fresh plan, and resume deployments once the service is stable.
