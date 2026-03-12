# Shopify ↔ GoHighLevel Two-App SaaS Architecture (Pre-Code Blueprint)

## 1) Supabase Data Model (Complete)

> Goal: support multi-tenant installs, bi-directional integrations, durable OAuth, idempotent event processing, auditable sync logs, and storefront asset deployment history.

### 1.1 Core tenancy and installation tables

#### `organizations`
Represents your SaaS tenant (one customer account in your platform).

- `id` uuid pk default `gen_random_uuid()`
- `name` text not null
- `owner_user_id` uuid null (if using Supabase Auth)
- `billing_plan` text not null default `'free'` check in (`free`,`pro`,`enterprise`)
- `status` text not null default `'active'` check in (`active`,`suspended`,`deleted`)
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Indexes:
- `organizations_owner_user_idx (owner_user_id)`
- `organizations_status_idx (status)`

#### `organization_members`
Optional RBAC for your dashboard.

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `user_id` uuid not null
- `role` text not null check in (`owner`,`admin`,`operator`,`viewer`)
- `created_at` timestamptz not null default `now()`

Constraints/Indexes:
- unique `(organization_id, user_id)`
- `org_members_user_idx (user_id)`

#### `shopify_shops`
Canonical Shopify install record.

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `shop_domain` citext not null unique (e.g. `example.myshopify.com`)
- `shopify_shop_id` bigint not null unique
- `app_install_status` text not null check in (`installed`,`uninstalled`,`pending_reauth`,`suspended`)
- `shop_plan_name` text null
- `shop_timezone` text null
- `shop_currency` text null
- `shop_owner_email` text null
- `scopes_granted` text[] not null default `'{}'`
- `is_embedded` boolean not null default true
- `installed_at` timestamptz null
- `uninstalled_at` timestamptz null
- `last_seen_at` timestamptz null
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Indexes:
- `shopify_shops_org_idx (organization_id)`
- `shopify_shops_status_idx (app_install_status)`
- `shopify_shops_plan_idx (shop_plan_name)`

#### `ghl_locations`
Canonical GHL connection target (usually sub-account/location).

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `ghl_company_id` text not null
- `ghl_location_id` text not null
- `display_name` text null
- `connection_status` text not null check in (`connected`,`disconnected`,`pending_reauth`,`revoked`)
- `scopes_granted` text[] not null default `'{}'`
- `connected_at` timestamptz null
- `disconnected_at` timestamptz null
- `last_seen_at` timestamptz null
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Constraints/Indexes:
- unique `(ghl_company_id, ghl_location_id)`
- `ghl_locations_org_idx (organization_id)`
- `ghl_locations_status_idx (connection_status)`

#### `integration_links`
Maps one Shopify shop to one GHL location (or many-to-many if desired).

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `shopify_shop_id` uuid fk -> `shopify_shops.id` on delete cascade
- `ghl_location_id` uuid fk -> `ghl_locations.id` on delete cascade
- `link_status` text not null check in (`active`,`paused`,`error`,`disconnected`)
- `default_owner_user_id` text null (GHL user owner assignment)
- `sync_mode` text not null default `'near_realtime'` check in (`near_realtime`,`batch`,`hybrid`)
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Constraints/Indexes:
- unique `(shopify_shop_id, ghl_location_id)`
- `integration_links_org_idx (organization_id)`
- `integration_links_status_idx (link_status)`

---

### 1.2 OAuth and credential tables

#### `oauth_connections`
Platform-agnostic connection metadata.

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `provider` text not null check in (`shopify`,`ghl`)
- `provider_subject` text not null (shop domain or ghl location)
- `connection_ref_type` text not null check in (`shopify_shop`,`ghl_location`)
- `connection_ref_id` uuid not null
- `status` text not null check in (`active`,`expired`,`revoked`,`reauth_required`,`error`)
- `last_oauth_at` timestamptz null
- `last_refresh_at` timestamptz null
- `expires_at` timestamptz null
- `last_error_code` text null
- `last_error_message` text null
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Constraints/Indexes:
- unique `(provider, connection_ref_type, connection_ref_id)`
- `oauth_connections_org_idx (organization_id)`
- `oauth_connections_status_idx (status)`
- `oauth_connections_expiry_idx (expires_at)`

#### `oauth_tokens`
Encrypted token storage with versioning + rotation history.

- `id` uuid pk
- `oauth_connection_id` uuid fk -> `oauth_connections.id` on delete cascade
- `token_version` int not null default 1
- `access_token_enc` text not null
- `refresh_token_enc` text null
- `id_token_enc` text null
- `token_type` text null
- `scope` text[] not null default `'{}'`
- `expires_at` timestamptz null
- `refresh_expires_at` timestamptz null
- `is_active` boolean not null default true
- `created_at` timestamptz not null default `now()`
- `rotated_at` timestamptz null

Constraints/Indexes:
- unique `(oauth_connection_id, token_version)`
- partial unique `one_active_token_per_connection` on `(oauth_connection_id)` where `is_active=true`
- `oauth_tokens_expiry_idx (expires_at)`

#### `oauth_state_store`
CSRF/nonce + PKCE verifier material.

- `id` uuid pk
- `provider` text not null
- `state` text not null unique
- `code_verifier_enc` text null
- `nonce` text null
- `organization_id` uuid null
- `shopify_shop_id` uuid null
- `ghl_location_id` uuid null
- `return_to` text null
- `expires_at` timestamptz not null
- `consumed_at` timestamptz null
- `created_at` timestamptz not null default `now()`

Indexes:
- `oauth_state_expiry_idx (expires_at)`
- `oauth_state_provider_idx (provider)`

#### `token_refresh_attempts`
Operational observability for refresh failures.

- `id` uuid pk
- `oauth_connection_id` uuid fk -> `oauth_connections.id` on delete cascade
- `attempted_at` timestamptz not null default `now()`
- `success` boolean not null
- `http_status` int null
- `error_code` text null
- `error_body` jsonb null
- `latency_ms` int null

Indexes:
- `token_refresh_attempts_conn_idx (oauth_connection_id, attempted_at desc)`

---

### 1.3 Sync and mapping tables

#### `sync_profiles`
Config for what objects sync and directional rules.

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `profile_name` text not null
- `is_default` boolean not null default true
- `sync_customers` boolean not null default true
- `sync_orders` boolean not null default true
- `sync_checkouts` boolean not null default true
- `direction` text not null default `'shopify_to_ghl'` check in (`shopify_to_ghl`,`bidirectional`)
- `opt_in_marketing_only` boolean not null default false
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Constraints:
- unique `(integration_link_id, profile_name)`
- partial unique `(integration_link_id)` where `is_default=true`

#### `field_mappings`
Per-object mapping from Shopify payloads to GHL contact/custom fields.

- `id` uuid pk
- `sync_profile_id` uuid fk -> `sync_profiles.id` on delete cascade
- `source_object` text not null check in (`customer`,`order`,`checkout`)
- `source_path` text not null (JSONPath-like: `customer.phone`)
- `target_object` text not null check in (`contact`,`opportunity`,`custom_field`)
- `target_field_key` text not null
- `transform_type` text not null default `'direct'` check in (`direct`,`concat`,`date_format`,`enum_map`,`phone_normalize`,`custom_function`)
- `transform_config` jsonb not null default `'{}'::jsonb
- `is_required` boolean not null default false
- `is_pii` boolean not null default true
- `precedence` int not null default 100
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Indexes:
- `field_mappings_profile_source_idx (sync_profile_id, source_object)`
- `field_mappings_target_idx (target_field_key)`

#### `identity_links`
Deterministic entity resolution between Shopify entities and GHL contacts.

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `entity_type` text not null check in (`customer`,`order`,`checkout`,`contact`)
- `shopify_customer_id` bigint null
- `shopify_order_id` bigint null
- `shopify_checkout_token` text null
- `ghl_contact_id` text not null
- `match_strategy` text not null check in (`shopify_id`,`email_exact`,`phone_e164`,`composite`,`manual`)
- `confidence_score` numeric(5,2) not null default 100.00
- `first_linked_at` timestamptz not null default `now()`
- `last_confirmed_at` timestamptz not null default `now()`

Indexes:
- `identity_links_integration_idx (integration_link_id, entity_type)`
- unique partial `(integration_link_id, shopify_customer_id)` where `shopify_customer_id is not null`
- unique partial `(integration_link_id, shopify_order_id)` where `shopify_order_id is not null`
- unique partial `(integration_link_id, shopify_checkout_token)` where `shopify_checkout_token is not null`
- `identity_links_ghl_contact_idx (integration_link_id, ghl_contact_id)`

#### `sync_jobs`
Inngest/job-level record (one logical run).

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `job_type` text not null check in (`webhook_event`,`backfill`,`manual_resync`,`repair`)
- `source_platform` text not null check in (`shopify`,`ghl`,`system`)
- `status` text not null check in (`queued`,`running`,`succeeded`,`partial`,`failed`,`dead_letter`)
- `priority` int not null default 100
- `started_at` timestamptz null
- `finished_at` timestamptz null
- `attempt_count` int not null default 0
- `max_attempts` int not null default 10
- `trigger_payload` jsonb not null default `'{}'::jsonb
- `error_summary` text null
- `created_at` timestamptz not null default `now()`

Indexes:
- `sync_jobs_link_status_idx (integration_link_id, status)`
- `sync_jobs_created_idx (created_at desc)`

#### `sync_events`
Event-level idempotency + processing outcome.

- `id` uuid pk
- `sync_job_id` uuid fk -> `sync_jobs.id` on delete cascade
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `event_source` text not null check in (`shopify_webhook`,`shopify_poll`,`ghl_webhook`,`manual`)
- `event_topic` text not null
- `event_idempotency_key` text not null
- `event_occurred_at` timestamptz null
- `payload` jsonb not null
- `payload_hash` text not null
- `status` text not null check in (`received`,`validated`,`transformed`,`dispatched`,`succeeded`,`failed`,`ignored_duplicate`)
- `failure_code` text null
- `failure_detail` text null
- `processed_at` timestamptz null
- `created_at` timestamptz not null default `now()`

Constraints/Indexes:
- unique `(integration_link_id, event_idempotency_key)`
- `sync_events_job_idx (sync_job_id)`
- `sync_events_status_idx (status)`
- `sync_events_topic_idx (event_topic, created_at desc)`

#### `sync_actions`
Fine-grained API operations executed for each event.

- `id` uuid pk
- `sync_event_id` uuid fk -> `sync_events.id` on delete cascade
- `action_type` text not null check in (`upsert_contact`,`upsert_custom_field`,`create_opportunity`,`tag_contact`,`note_contact`)
- `target_platform` text not null check in (`ghl`,`shopify`)
- `request_body` jsonb not null
- `response_body` jsonb null
- `http_status` int null
- `latency_ms` int null
- `status` text not null check in (`pending`,`success`,`retryable_error`,`permanent_error`)
- `attempt_number` int not null default 1
- `executed_at` timestamptz null
- `created_at` timestamptz not null default `now()`

Indexes:
- `sync_actions_event_idx (sync_event_id)`
- `sync_actions_status_idx (status)`

#### `dead_letter_queue`
Persist non-recoverable events for replay tooling.

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `sync_event_id` uuid fk -> `sync_events.id` on delete set null
- `reason_code` text not null
- `reason_detail` text null
- `payload` jsonb not null
- `first_failed_at` timestamptz not null default `now()`
- `last_failed_at` timestamptz not null default `now()`
- `retry_after` timestamptz null
- `resolved_at` timestamptz null

Indexes:
- `dlq_link_idx (integration_link_id, resolved_at)`

---

### 1.4 Asset deployment tables (GHL → Shopify storefront)

#### `asset_templates`
Logical template in your app representing a GHL asset package.

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `template_type` text not null check in (`form_embed`,`funnel_embed`,`workflow_trigger`,`script_snippet`)
- `name` text not null
- `source_ghl_asset_id` text not null
- `version` int not null default 1
- `config` jsonb not null default `'{}'::jsonb
- `is_active` boolean not null default true
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Indexes:
- `asset_templates_org_idx (organization_id, template_type)`

#### `asset_deployments`
Each deployment attempt and resulting status.

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `asset_template_id` uuid fk -> `asset_templates.id` on delete restrict
- `shopify_target` text not null check in (`theme_app_extension`,`script_tag`,`app_embed_block`,`metafield`,`page`)
- `target_identifier` text null (theme id, page id, metafield namespace/key)
- `deployment_status` text not null check in (`pending`,`deploying`,`deployed`,`failed`,`rolled_back`,`removed`)
- `deployment_version` int not null default 1
- `deployed_artifact` jsonb null
- `rollback_artifact` jsonb null
- `error_detail` text null
- `deployed_at` timestamptz null
- `removed_at` timestamptz null
- `created_by` uuid null
- `created_at` timestamptz not null default `now()`
- `updated_at` timestamptz not null default `now()`

Indexes:
- `asset_deployments_link_status_idx (integration_link_id, deployment_status)`
- `asset_deployments_template_idx (asset_template_id)`

#### `asset_deployment_logs`
Append-only deployment execution and audit trail.

- `id` uuid pk
- `asset_deployment_id` uuid fk -> `asset_deployments.id` on delete cascade
- `stage` text not null check in (`validate`,`render`,`upload`,`activate`,`verify`,`rollback`)
- `status` text not null check in (`started`,`success`,`failed`)
- `message` text null
- `meta` jsonb not null default `'{}'::jsonb
- `logged_at` timestamptz not null default `now()`

Indexes:
- `asset_deployment_logs_deployment_idx (asset_deployment_id, logged_at)`

---

### 1.5 Webhook integrity + audit tables

#### `webhook_endpoints`
Tracks registered webhook subscriptions per provider.

- `id` uuid pk
- `integration_link_id` uuid fk -> `integration_links.id` on delete cascade
- `provider` text not null check in (`shopify`,`ghl`)
- `topic` text not null
- `endpoint_url` text not null
- `provider_webhook_id` text null
- `status` text not null check in (`active`,`paused`,`failed`,`deleted`)
- `last_validated_at` timestamptz null
- `created_at` timestamptz not null default `now()`

Indexes:
- unique `(integration_link_id, provider, topic)`

#### `webhook_receipts`
Stores every inbound webhook for signature verification and replay defense.

- `id` uuid pk
- `provider` text not null
- `integration_link_id` uuid null fk -> `integration_links.id` on delete set null
- `topic` text null
- `external_event_id` text null
- `headers` jsonb not null
- `raw_body` text not null
- `body_hash` text not null
- `signature_valid` boolean not null
- `received_at` timestamptz not null default `now()`
- `processed_event_id` uuid null fk -> `sync_events.id` on delete set null

Indexes:
- `webhook_receipts_provider_idx (provider, received_at desc)`
- `webhook_receipts_eventid_idx (external_event_id)`

#### `audit_logs`
Security and admin actions (disconnect, reauth, field map edits).

- `id` uuid pk
- `organization_id` uuid fk -> `organizations.id` on delete cascade
- `actor_type` text not null check in (`user`,`system`,`support`)
- `actor_id` text null
- `action` text not null
- `target_type` text not null
- `target_id` text not null
- `before_data` jsonb null
- `after_data` jsonb null
- `ip_address` inet null
- `created_at` timestamptz not null default `now()`

Indexes:
- `audit_logs_org_idx (organization_id, created_at desc)`
- `audit_logs_action_idx (action, created_at desc)`

---

### 1.6 Security + operations requirements for Supabase

- Use **Row Level Security** on all tenant data (`organization_id` constrained by JWT claims).
- Store token material encrypted:
  - App-level envelope encryption (`KMS`/`libsodium`) before DB write.
  - Never expose decrypted tokens in SQL views.
- Use `pg_cron` or Inngest scheduled jobs for:
  - token refresh window checks (`expires_at < now()+15 min`)
  - stale webhook subscriptions revalidation
  - orphan/dead-letter replay windows
- Add partitioning by month for high-volume tables after scale threshold (>10M rows):
  - `sync_events`, `sync_actions`, `webhook_receipts`.

---

## 2) OAuth Flows (Shopify + GHL) End-to-End

### 2.1 Shopify OAuth (public app, embedded)

1. Merchant starts install from Shopify App Store.
2. Your `/api/shopify/auth/start` validates `shop` domain and creates `oauth_state_store` record with state+PKCE.
3. Redirect to Shopify authorize URL with required scopes + state.
4. Shopify returns `code` + `state` to callback.
5. Callback validates state, HMAC, TTL, and one-time consumption.
6. Exchange code for access token.
7. Upsert `organizations` (if new), `shopify_shops`, `oauth_connections(provider=shopify)`, and `oauth_tokens`.
8. Register mandatory webhooks (`app/uninstalled`, `customers/*`, `orders/*`, `checkouts/*`).
9. Mark `shopify_shops.app_install_status='installed'`, persist granted scopes.
10. Redirect to embedded app home via App Bridge.

Token behavior:
- Shopify Admin API offline token is long-lived; treat as non-expiring but revocable.
- If any API call returns unauthorized/revoked, set oauth status `reauth_required` and block sync.

Disconnect path:
- On `app/uninstalled` webhook:
  - mark `shopify_shops.app_install_status='uninstalled'`
  - mark related `oauth_connections.status='revoked'`
  - soft-disable integration links
  - enqueue cleanup/uninstall tasks.

### 2.2 GHL OAuth (public marketplace app)

1. User clicks “Connect GoHighLevel” in your app.
2. Create `oauth_state_store` for provider `ghl`, with state(+PKCE if supported).
3. Redirect to GHL authorization endpoint.
4. Callback validates state and exchanges code for `access_token` + `refresh_token` + expiry.
5. Fetch identity/context (`companyId`, `locationId`, user) from GHL API.
6. Upsert `ghl_locations`, `oauth_connections(provider=ghl)`, `oauth_tokens`.
7. Attach or create `integration_links` between selected Shopify shop and GHL location.
8. Persist webhook subscriptions/callback configuration if GHL supports event push for your use case.

Refresh logic:
- Background refresh at T-15 minutes (and jitter).
- On successful refresh:
  - insert new `oauth_tokens` row (`token_version+1`, active=true)
  - set previous token `is_active=false`
  - update `oauth_connections.last_refresh_at/expires_at/status='active'`.
- On refresh failure due to transient network/5xx:
  - exponential backoff with max attempts
  - keep status active until hard expiry.
- On invalid_grant/revoked:
  - set status `reauth_required`
  - pause sync job dispatch
  - surface reconnect CTA in UI.

Disconnect path:
- User-driven disconnect in your app:
  - optionally call provider revoke endpoint
  - set `ghl_locations.connection_status='disconnected'`
  - set `oauth_connections.status='revoked'`
  - pause all integration links.

### 2.3 Unified token middleware behavior

For every outbound API call:
1. Resolve `oauth_connection` for target provider.
2. If status not `active`, fail fast with typed integration error.
3. If expiring soon and provider has refresh tokens, refresh synchronously once (single-flight lock by `oauth_connection_id`).
4. Use active access token.
5. If 401/403 from provider:
   - attempt one forced refresh (GHL only)
   - if still unauthorized, mark `reauth_required`, send alert, route event to retry/dead-letter.

---

## 3) PII Sync Pipeline Edge Cases & Controls

### 3.1 Identity and deduplication

- **Duplicate email across multiple people** (shared inbox): do not hard-merge automatically; use composite match (`email + phone` or `email + zip`).
- **Phone normalization issues**: enforce E.164 normalization before matching.
- **Guest checkouts without customer id**: map via checkout token + email, later reconcile to customer id when created.
- **Order arrives before customer webhook**: allow upsert-by-order with deferred enrichment job.
- **Manual edits in GHL causing drift**: store `last_source_of_truth` per field (optional extension table) and resolve conflict by per-field precedence policy.

### 3.2 Partial/dirty data

- Null last name, missing phone, malformed email.
- International addresses with non-US formats.
- Customer deleted/redacted in Shopify (GDPR requests).

Controls:
- Field-level validators before transform.
- Non-blocking partial sync: create/update contact with minimal required keys, queue enrichment retry.
- Keep raw payload hash and schema version to support replay after mapper changes.

### 3.3 Webhook reliability and idempotency

- Duplicate webhook deliveries (normal behavior).
- Out-of-order event arrival.
- Burst storms during flash sales.
- Signature mismatch due to body parsing mistakes.

Controls:
- Preserve raw body for HMAC verification.
- `event_idempotency_key` uniqueness per integration.
- Queue-based processing with per-shop concurrency limits.
- Event version comparison (`updated_at` guard) to avoid stale overwrite.

### 3.4 Rate limits and backpressure

- GHL API 429 or quota exhaustion.
- Shopify API leaky bucket constraints.

Controls:
- Central throttler per provider + per tenant key.
- Honor `Retry-After` headers.
- Adaptive batching for bulk backfills.
- Circuit breaker: pause non-critical actions when repeated 429/5xx threshold crossed.

### 3.5 Plan and platform variability

- Shopify plan/features can affect available APIs, checkout extensibility, and script capabilities.
- Theme architecture differences (Online Store 2.0 vs legacy) impact deployment method.

Controls:
- Capability detection at install (store supported deploy targets).
- Fallback deployment matrix (theme app extension preferred, script tag fallback).
- Per-shop feature flags in config (optional: `shop_capabilities` table).

### 3.6 PII safety edge cases

- Logging accidental PII into plain logs.
- Cross-tenant leak via bad query filters.
- Long-term retention beyond stated policy.

Controls:
- Structured log redaction middleware.
- RLS + automated tests for tenant isolation.
- Data retention jobs (`sync_events` payload purge/anonymize after N days while keeping metadata).

---

## 4) Marketplace Compliance / Approval Risks

### 4.1 Shopify App Store risks

- **Data minimization**: requesting more scopes than required is a common rejection.
- **PII disclosure**: must clearly explain what data is collected, stored, shared, and why.
- **Webhook security**: signature validation and secure storage expected.
- **Uninstall behavior**: must stop processing quickly and handle data deletion requests.
- **Embedded UX requirements**: app must work in embedded context and follow App Bridge/polaris expectations.
- **Performance/reliability**: slow auth callback or broken onboarding can fail review.

Must-have artifacts:
- Privacy policy + DPA alignment.
- Scope justification matrix.
- Data retention/deletion SOP (including GDPR/CCPA DSAR flow).

### 4.2 GoHighLevel marketplace risks

- **Token handling**: encrypted at rest and strict access controls.
- **Tenant isolation**: no cross-location data leakage.
- **Reauth UX**: clear reconnect path when tokens expire/revoke.
- **Rate-limit friendliness**: no abusive burst behavior.
- **Accurate listing claims**: app behavior must match marketplace description.

Must-have artifacts:
- Security architecture one-pager (encryption, key management, access policy).
- Incident response + breach notification process.
- Support workflow for disconnect/reconnect and failed sync repair.

### 4.3 Cross-platform legal/compliance checklist

- Lawful basis for processing PII documented.
- Customer consent model for marketing sync (respect Shopify marketing opt-in semantics).
- Right-to-access/export/delete workflows implemented.
- Subprocessor list published (Supabase, Vercel, queue providers, monitoring vendors).
- Regional data transfer posture documented (SCCs if needed).
- Audit trail retained for admin/security actions.

---

## 5) Suggested Implementation Order (so architecture stays stable)

1. Build schema + migrations + RLS first.
2. Implement OAuth flows and token refresh service with integration tests.
3. Implement webhook receipt verification + idempotent event ingestion.
4. Implement transform/mapping engine and deterministic dedupe logic.
5. Add deployment subsystem (asset templates/deployments/rollback).
6. Add observability dashboards (token health, event lag, DLQ volume).
7. Run compliance readiness review before marketplace submission.

This sequence minimizes rework: auth + idempotency + schema are the highest-leverage foundations for everything else.
