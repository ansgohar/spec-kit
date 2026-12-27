# Common library feature inventory for specifications

This is a source-based inventory of common library version 3.3.0. Use each **F-xx** section as input to a Spec Kit feature specification. The user stories describe the value to a consuming service; the acceptance criteria describe what the current library does. The target is **behavioral compatibility**, including existing defaults, edge cases, and bean activation rules.

The library is a Java 25 / Spring Boot 4.0.5 Maven dependency. It provides Spring components, configuration, interfaces, DTOs, and a JPA base class. It does not contain application controllers, repositories, migrations, authorization rules, or a custom SQS publishing abstraction.

## Feature index

| ID | Spec Kit feature | Main capability |
| --- | --- | --- |
| F-01 | Region detection and configuration | Resolve AE, EU, UK from hosts and configured values |
| F-02 | Standard API responses | Build success and error response envelopes |
| F-03 | Pagination response contracts | Carry items and pagination metadata |
| F-04 | Domain exception mapping | Turn named exceptions into HTTP errors |
| F-05 | Validation and malformed input errors | Report field errors and invalid enum values |
| F-06 | Safe server, database, and framework errors | Hide internals while preserving relevant statuses |
| F-07 | Localized messages | Select language and resolve service/common messages |
| F-08 | Shared persistence fields | UUID ID, audit timestamps, soft-delete visibility |
| F-09 | Regional S3 resource resolution | Map bucket aliases and regions to buckets/clients |
| F-10 | S3 object storage | Upload, download, delete, check, presign |
| F-11 | Regional SNS resource resolution | Map topic aliases and regions to ARNs/clients |
| F-12 | SNS publishing | Publish one message or batches |
| F-13 | SQS consumer infrastructure | Provide client, converter, template, listener factory |
| F-14 | AWS configuration visibility | Log configured queues, topics, buckets at startup |
| F-15 | Incoming HTTP tracing | Bridge AWS X-Ray/B3 headers into request context |
| F-16 | Outgoing Feign tracing | Propagate trace headers to downstream requests |
| F-17 | HTTP request logging | Log request details with a payload length cap |

## F-01 — Region detection and configuration

**User story:** As a service that operates in multiple markets, I want a consistent way to determine the logical region for a request and to read configured fallback regions, so that regional resources are selected consistently.

**Acceptance criteria from the current library:**

- The logical `Region` values are `AE`, `EU`, and `UK`.
- `Region.get(host)` recognizes the exact hard-coded base domain in `Region.java` and its subdomains: the `.ae` domain → `AE`; the `.uk` and `.co.uk` domains → `UK`; the `.com` and `.eu` domains → `EU`. An unrelated domain, null, or blank input resolves to `EU`. Copy the base-domain constant from source when implementing parity; the base domain is intentionally omitted from this document.
- Host normalization trims whitespace, ignores case, accepts a URL or host, removes a path, port, and trailing dot, and does not treat lookalike domains as company domains.
- `Region.fromValue(value)` trims and parses a region without case sensitivity; null, blank, or unknown values raise `IllegalArgumentException`.
- `RegionHelper` exposes host resolution plus `default.region` and `common.region`, each defaulting to `AE`. These configured values pass through `Region.fromValue`.

**Bean activation:** `Region` is an enum, not a bean. `RegionHelper` is an unconditional `@Component` when its package is scanned; no AWS SDK class is required.

**Source:** `Region.java`, `RegionHelper.java`, `RegionTest.java`.

## F-02 — Standard API responses

**User story:** As an API consumer, I want a consistent response body, so that success data and errors can be handled predictably.

**Acceptance criteria from the current library:**

- `RestApiResponse<T>` exposes `success`, `code`, `message`, optional `meta`, `data`, and optional `errors`. Null fields are omitted from JSON.
- A data constructor and `success(...)` factories set `success=true`, code `"1"`, and message `"Operation completed successfully"`. Factories can attach `MetaData`.
- The `success(String message, ...)` overloads accept a message argument but still use the fixed success message. `ResponseCode.FAILED` is code `"-1"` with message `"Internal server error"`.
- `error()` sets `success=false`, the configurable default error code, and message `"Internal server error"`. Other error factories accept a message or a code and message.
- `ApiError` is a second error contract with `code`, `message`, and optional nested `errors` entries containing `field` and `message`; null fields are omitted. The global exception handler uses this contract, not `RestApiResponse<T>`.
- `service.error.code` supplies the default error code, falling back to `UNKNOWN_SERVICE_ERROR` when the Spring component initializes.
- `ApiErrorResponseBuilder` accepts a `code` argument but does not assign it to `ApiError`; the DTO builder uses the current static default error code instead.

**Bean activation:** The response models and `ResponseCode` are not beans. `DefaultErrorCodeProvider` is an unconditional `@Component` when scanned; it sets a static default code from configuration.

**Source:** `RestApiResponse.java`, `ResponseCode.java`, `ApiError.java`, `DefaultErrorCodeProvider.java`.

## F-03 — Pagination response contracts

**User story:** As an API consumer, I want a page of results with navigation counts, so that I can display and navigate large collections.

**Acceptance criteria from the current library:**

- `ApiPaginatedResponse<T>` carries a `data` list and `meta` with `pageSize`, `pageCount`, `from`, `to`, `total`, and `page`; null fields are omitted.
- The separate `MetaData` type has the same count/range/page fields plus nullable `hasNext`. It can be attached to `RestApiResponse<T>`.
- The library defines these DTOs but does not calculate pagination values, query data, or enforce page numbering rules.

**Bean activation:** `ApiPaginatedResponse` and `MetaData` are DTOs created by callers, not Spring beans.

**Source:** `ApiPaginatedResponse.java`, `MetaData.java`, `RestApiResponse.java`.

## F-04 — Domain exception mapping

**User story:** As an API developer, I want reusable exceptions to produce predictable HTTP statuses and messages, so that each service does not have to repeat error handling.

**Acceptance criteria from the current library:**

- Each domain exception extends `BaseException` and accepts a message key/text plus optional formatting arguments.
- The one-argument `BaseException` constructor stores `args=null`; its varargs constructor stores the supplied argument array.
- `BadRequestException` and `RateLimitException` map to HTTP 400; `ResourceInUsageException` also maps to 400.
- `UnAuthorizedException` and `InvalidTokenException` map to 401; `ForbiddenException` maps to 403; `NotFoundException` maps to 404; `ConflictException` and `DuplicateResourceException` map to 409.
- `IllegalArgumentException` maps to 400. An unhandled `BaseException` and `InternalSeverErrorException` map to a safe HTTP 500 response.
- For client errors, the handler tries to localize the exception message as a message key, interpolates its arguments, and otherwise uses that message as the fallback.

**Bean activation:** Exception types and `ApiErrorResponseBuilder` are not beans. `GlobalExceptionHandler` is an unconditional `@ControllerAdvice` when scanned and requires a `MessageSource` bean.

**Source:** `exception types`, `GlobalExceptionHandler.java`, `ApiErrorResponseBuilder.java`.

## F-05 — Validation and malformed input errors

**User story:** As an API consumer, I want actionable 400 responses for invalid input, so that I can correct a request.

**Acceptance criteria from the current library:**

- `MethodArgumentNotValidException` produces HTTP 400 with a localized `validation.failed` summary and one `field`/`message` entry for each binding field error.
- `ConstraintViolationException` produces HTTP 400 with the same summary and an entry for each violation's property path and message.
- An unreadable request body produces HTTP 400 with localized `error.malformed.request.body`.
- If JSON deserialization fails because a field value is not a valid enum constant, the HTTP 400 message names the field and lists the enum's available values.
- If a method argument is not a valid enum constant, the HTTP 400 message names the parameter and lists its available values. Other method argument type mismatches produce HTTP 400 with the exception message.
- The response uses `ApiError`; the separate top-level `FieldError` DTO exists, while the handler actually uses `ApiError.FieldError`.

**Bean activation:** Validation handling is part of the same unconditional `GlobalExceptionHandler` advice when scanned; the error DTOs are not beans.

**Source:** `GlobalExceptionHandler.java`, `ApiError.java`, `FieldError.java`.

## F-06 — Safe server, database, and framework errors

**User story:** As an API operator and consumer, I want server failures to return stable, safe messages while retaining useful HTTP statuses, so that internal details are not exposed.

**Acceptance criteria from the current library:**

- Unexpected runtime and checked exceptions return HTTP 500 with localized `error.internal.server`; the actual exception is logged.
- `SQLException`, and runtime causes containing SQL, Spring data access, or Hibernate JDBC exceptions, return HTTP 503 with localized `error.database.unavailable`; the actual exception is logged.
- Spring optimistic locking failures return HTTP 409 with localized `error.optimistic.lock`. Spring Security access denied failures return HTTP 403 when that class is available.
- In its catch-all `handleException(Exception)` method, the advice preserves a recognized non-5xx status when the argument implements Spring `ErrorResponse`. That method returns a generic internal error for other cases; `handleRuntime(RuntimeException)` has its own logic and returns 500 for otherwise unrecognized runtime exceptions.
- The global advice returns `ApiError` bodies. Response messages for server errors do not include exception text.

**Bean activation:** Server and database error handling is part of the same unconditional `GlobalExceptionHandler` advice when scanned; there is no database classpath condition on the advice.

**Source:** `GlobalExceptionHandler.java`, `GlobalExceptionHandlerTest.java`.

## F-07 — Localized messages

**User story:** As a caller, I want messages in a supported language, so that validation and error feedback is understandable in my locale.

**Acceptance criteria from the current library:**

- Resolve locale from the `Accept-Language` header. Supported languages are English, Arabic, Russian, Polish, French, and German; English is the default.
- Load UTF-8 service messages from `classpath:i18n/messages` first and shared messages from `classpath:i18n/common-messages` second. Disable fallback to the server's system locale.
- Shared bundles contain the seven keys used for internal, database, optimistic lock, validation, malformed body, invalid enum field, and invalid enum parameter errors in all six supported languages.
- If a message key cannot be found, exception handling uses the provided default text/key.

**Bean activation:** `LocaleResolverConfig` and `MessageSourceConfig` are unconditional `@Configuration` classes when scanned; each declares one `@Bean` (`LocaleResolver` and `MessageSource`, respectively). The property bundles are classpath resources, not beans.

**Source:** `LocaleResolverConfig.java`, `MessageSourceConfig.java`, `message bundles`, `MessageSourceConfigTest.java`.

## F-08 — Shared persistence fields

**User story:** As a developer of JPA entities, I want shared identifiers, audit timestamps, and soft-delete visibility, so that entities follow one persistence convention.

**Acceptance criteria from the current library:**

- `BaseEntity` is a JPA `@MappedSuperclass` with generated UUID `id`, `OffsetDateTime createdAt`, `OffsetDateTime updatedAt`, and non-nullable `is_deleted` defaulting to false.
- Hibernate fills creation and update timestamps; the creation timestamp is not updatable.
- Hibernate `@SQLRestriction("is_deleted = false")` filters soft-deleted rows from normal entity reads.
- Equality/hash code include only the ID. The library does not implement a delete operation that changes `isDeleted`, repositories, or database migrations.

**Bean activation:** `BaseEntity` is a mapped superclass, not a Spring bean. Its behavior applies when a consuming JPA entity extends it and the JPA/Hibernate classes are available.

**Source:** `BaseEntity.java`.

## F-09 — Regional S3 resource resolution

**User story:** As a service storing files in multiple regions, I want a logical bucket alias to resolve to the correct bucket and AWS client, so that application code does not embed physical bucket names.

**Acceptance criteria from the current library:**

- Bind `aws.s3.buckets.<alias>.configs[]`, each with logical `region`, AWS `awsRegion`, and `bucketName`.
- A bucket alias plus `Region` resolves the configured bucket name, S3 client, or presigner. Region matching ignores case; a missing alias, missing region, or null region raises `IllegalArgumentException`.
- Create an S3 client or presigner lazily on the first request for its AWS region, then cache and reuse it by AWS region. Looking up only a bucket name does not create either resource. Rebuild a cached S3 client when detected as closed; the presigner cache has no equivalent closed-resource check. AWS SDK default credential resolution is used.
- S3 components are conditional on the S3 SDK class being present.

**Bean activation:** `S3BucketResolver` is a scanned `@Service` only when SDK `S3Client` is on the runtime classpath. Its `@EnableConfigurationProperties` registers `AwsS3Properties` when the resolver applies. The resolver bean can be created at startup with empty client caches; each S3 client and presigner is created later on first use for its AWS region.

**Source:** `AwsS3Properties.java`, `S3BucketResolver.java`.

## F-10 — S3 object storage

**User story:** As a service handling stored objects, I want common object operations against a regional bucket, so that file handling is consistent.

**Acceptance criteria from the current library:**

- `StorageService.upload(alias, region, key, byte[], contentType)` writes the object and its content type.
- `download(...)` returns a streaming content `InputStream` plus last modified time, content length, and content type. The caller receives the stream and must close it.
- `delete(...)` deletes an object. `exists(...)` performs a HEAD request and returns false only when the SDK throws `NoSuchKeyException`; other failures propagate.
- `generatePresignedUrl(..., Duration expiration)` returns a presigned **GET** URL for the selected object and expiration.
- AWS operation failures are logged and rethrown. The interface does not define multipart upload, listing, presigned upload, retry policy, or encryption behavior.

**Bean activation:** `StorageService` is an interface, not a bean. Its `S3Service` implementation is a scanned `@Service` only when SDK `S3Client` is present; it needs the `S3BucketResolver` bean. Creating the service bean does not itself create an S3 client.

**Source:** `StorageService.java`, `S3Service.java`.

## F-11 — Regional SNS resource resolution

**User story:** As a service publishing regional events, I want a logical topic alias to resolve to the right ARN and client, so that publishers are independent of physical SNS resources.

**Acceptance criteria from the current library:**

- Bind `aws.sns.topics.<alias>.configs[]`, each with logical `region`, AWS `awsRegion`, and `topicArn`.
- A topic alias plus `Region` resolves the ARN or an SNS client. Region matching ignores case; a missing alias, missing region, or null region raises `IllegalArgumentException`.
- Create an SNS client lazily on the first client request for its AWS region, then cache and reuse it by AWS region. Looking up only a topic ARN does not create a client. Rebuild a cached SNS client when detected as closed. AWS SDK default credential resolution is used.
- SNS components are conditional on the SNS SDK class being present.

**Bean activation:** `SnsTopicResolver` is a scanned `@Service` only when SDK `SnsClient` is on the runtime classpath. Its `@EnableConfigurationProperties` registers `AwsSnsProperties` when the resolver applies. The resolver bean can be created at startup with an empty client cache; each SNS client is created later on first use for its AWS region.

**Source:** `AwsSnsProperties.java`, `SnsTopicResolver.java`.

## F-12 — SNS publishing

**User story:** As a service emitting events, I want to publish one message or a list of messages to a regional SNS topic, so that callers use the same serialization and topic resolution rules.

**Acceptance criteria from the current library:**

- `PublisherService.publish(topicAlias, region, message)` sends a string unchanged or JSON-serializes another object, sets the resolved topic ARN, and sets `messageGroupId` to `spring.application.name` (default `common-service`).
- `publishBatch(...)` returns immediately for a null or empty list. Otherwise it serializes each message, assigns a UUID entry ID and the same group ID, then sends chunks of at most 10 SNS entries.
- Topic ARN resolution happens before the publish `try` block. A missing topic or region therefore propagates `IllegalArgumentException` without the SNS failure wrapper; a null/empty batch returns before any topic lookup.
- For single publish, an exception is logged and wrapped as `RuntimeException("Failed to publish to SNS", cause)`. Batch exceptions are wrapped similarly with `"Failed to publish batch to SNS"`.
- A batch response containing failed entries is only logged as a warning; the method does not retry or report those entries to the caller.

**Bean activation:** `PublisherService` is an interface, not a bean. Its `SnsPublisher` implementation is a scanned `@Service` only when SDK `SnsClient` is present; it also needs `SnsTopicResolver` and a Jackson `JsonMapper` bean. Creating the publisher bean does not itself create an SNS client.

**Source:** `PublisherService.java`, `SnsPublisher.java`.

## F-13 — SQS consumer infrastructure

**User story:** As a service consuming SQS messages, I want shared client, conversion, and listener settings, so that consumers handle JSON and acknowledgement consistently.

**Acceptance criteria from the current library:**

- Bind logical queue names from `aws.sqs.queues.<alias>`; this is a configuration map, not a queue resolver or publisher API.
- If the SQS SDK class is present, provide an `SqsAsyncClient` using SDK default credentials and `spring.cloud.aws.region.static` (default `me-central-1`).
- Provide an `SqsTemplate` backed by that client and an `SqsMessagingMessageConverter` backed by a Jackson JSON converter. Payloads are serialized as strings and strict content-type matching is disabled.
- Provide the bean `sqsListenerContainerFactory` with manual acknowledgement. Its asynchronous error handler logs the failure and completes normally.
- Each bean is conditional on a missing equivalent bean, so a consuming service can supply its own. The library does not define a listener method or explicitly acknowledge messages.
- Unlike S3 and SNS clients, the default SQS client is constructed when the Spring bean is created at application startup if this configuration applies.

**Bean activation:** `AwsSqsConfig` applies only when SDK `SqsAsyncClient` is present. It enables `AwsSqsProperties`. Its client, template, converter, and listener-factory `@Bean` methods each require a missing equivalent bean; the last three have additional Spring Cloud AWS class conditions. The default client is normally instantiated at startup; the converter requires a Jackson `JsonMapper` bean.

**Source:** `AwsSqsProperties.java`, `AwsSqsConfig.java`.

## F-14 — AWS configuration visibility

**User story:** As an operator, I want the configured AWS resource mappings logged at startup, so that deployment configuration can be checked.

**Acceptance criteria from the current library:**

- After Spring singleton initialization, log configured SQS queue aliases/names, SNS topic aliases with logical/AWS regions and ARNs, and S3 bucket aliases with logical/AWS regions and bucket names.
- For SQS log labels, use `default.region` (default `AE`) and `spring.cloud.aws.region.static` (default `me-central-1`).
- Omit empty resource sections. The logger reports configuration only; it does not check resource existence or connectivity.

**Bean activation:** `AwsResourceLogger` is an unconditional scanned `@Component` and runs after singleton initialization even when all three AWS properties beans are absent; those constructor parameters are nullable. It still logs its header and footer in that case.

**Source:** `AwsResourceLogger.java`.

## F-15 — Incoming HTTP tracing

**User story:** As an operator tracing a request, I want incoming AWS X-Ray or B3 IDs preserved through the service and returned to the caller, so that logs and downstream calls can be correlated.

**Acceptance criteria from the current library:**

- A highest-precedence, once-per-request filter reads `X-Amzn-Trace-Id`, extracting its `Root` into a trace ID and `Parent` into a span ID. If no root is available, it tries `X-B3-TraceId`/`X-Trace-Id` and `X-B3-SpanId`/`X-Span-Id`.
- For an AWS root split into at least three hyphen-separated parts, the trace ID is the second and third parts joined; otherwise hyphens are removed from that root. The filter does not validate incoming trace ID format.
- Missing trace and span IDs are generated. When the AWS trace header is absent, an AWS-style root header is generated for propagation.
- Put `awsTraceId`, `traceId`, and `spanId` into SLF4J MDC and Log4j `ThreadContext`; remove them in a `finally` block after request processing.
- Wrap the request so downstream tracing sees `X-B3-TraceId`, `X-B3-SpanId`, `X-B3-Sampled: 1`, and `X-Trace-Id`; set nonblank `X-Trace-Id` and `X-Amzn-Trace-Id` response headers.
- The project also declares Brave/Micrometer tracing, Zipkin, and datasource observation dependencies and configures Brave B3 propagation. Export configuration is left to consuming services.

**Bean activation:** `AwsXRayTracingFilter` is an unconditional scanned `@Component`. `TracingConfig` is an unconditional scanned `@Configuration` declaring a Brave `Propagation.Factory` bean. Neither has an AWS SDK classpath condition; they require their servlet/logging/tracing classes to be available.

**Source:** `AwsXRayTracingFilter.java`, `TracingConfig.java`, `pom.xml`.

## F-16 — Outgoing Feign tracing

**User story:** As a service making Feign calls, I want correlation IDs forwarded, so that a request can be traced across services.

**Acceptance criteria from the current library:**

- A global Feign `RequestInterceptor` reads `awsTraceId`, `traceId`, and `spanId` from MDC.
- Forward nonblank values as `X-Amzn-Trace-Id`, `X-Trace-Id`, `X-Span-Id`, `X-B3-TraceId`, and `X-B3-SpanId` as applicable.
- Always set `X-B3-Sampled: 1`, including when no IDs are in MDC.

**Bean activation:** `FeignTracingConfig` is an unconditional scanned `@Configuration` declaring a `RequestInterceptor` bean. There is no `@ConditionalOnClass` for Feign; its referenced Feign classes must be available.

**Source:** `FeignTracingConfig.java`.

## F-17 — HTTP request logging

**User story:** As an operator, I want incoming HTTP request details logged, so that I can diagnose requests.

**Acceptance criteria from the current library:**

- Register a Spring `CommonsRequestLoggingFilter` that includes query strings, request payloads, and headers.
- Set the maximum logged payload length to 10,000 and use `Received request: ` as the after-request log prefix.
- The current filter does not configure header or payload redaction.

**Bean activation:** `LoggingConfig` is an unconditional scanned `@Configuration` declaring a `CommonsRequestLoggingFilter` bean. There is no web classpath condition; its referenced Spring Web classes must be available.

**Source:** `LoggingConfig.java`.

## Shared configuration and integration contract

| Setting | Current meaning/default | Feature |
| --- | --- | --- |
| `default.region` | Logical default region, `AE`; also used as SQS startup log label | F-01, F-14 |
| `common.region` | Logical common region, `AE` | F-01 |
| `service.error.code` | Default API error code, `UNKNOWN_SERVICE_ERROR` | F-02–F-06 |
| `spring.application.name` | SNS message group ID, `common-service` | F-12 |
| `spring.cloud.aws.region.static` | SQS client AWS region, `me-central-1` | F-13, F-14 |
| `aws.s3.buckets.<alias>.configs[]` | `region`, `awsRegion`, `bucketName` | F-09, F-10 |
| `aws.sns.topics.<alias>.configs[]` | `region`, `awsRegion`, `topicArn` | F-11, F-12 |
| `aws.sqs.queues.<alias>` | Queue name string | F-13, F-14 |
| `i18n/messages*.properties` | Service-provided message bundles loaded before shared bundles | F-07 |

Consuming Spring services must include or scan the relevant library components and configuration. Several AWS and JPA-related dependencies are Maven `provided` scope; their availability is a consuming-service concern. `pom.xml` also declares RDS, STS, HikariCP, PostgreSQL, OpenFeign, and observation dependencies, but this repository contains **no** RDS IAM authentication implementation, database connection setup, or automatic Feign client definitions. Do not turn dependency names alone into feature promises.

### Classpath-dependent bean activation

The common library JAR must be present, and the consuming application must scan or import its components. Having that JAR does not by itself add the Maven `provided` dependencies to the consuming application's runtime classpath. Spring's `@ConditionalOnClass` checks the runtime classpath before registering the guarded components.

| Runtime class available | Guarded components | When the AWS client is created |
| --- | --- | --- |
| S3 SDK `S3Client` | `S3BucketResolver` and `S3Service` are registered only when this class is present | Lazily on first S3 client request for an AWS region; presigners are also lazy |
| SNS SDK `SnsClient` | `SnsTopicResolver` and `SnsPublisher` are registered only when this class is present | Lazily on first SNS client request for an AWS region |
| SQS SDK `SqsAsyncClient` | `AwsSqsConfig` applies only when this class is present | The default `SqsAsyncClient` bean is built during startup |

Within `AwsSqsConfig`, the template, message converter, and listener factory have additional class-presence conditions for their Spring Cloud AWS types, and all four SQS beans have `@ConditionalOnMissingBean` so an application can provide its own. These checks are not a complete guarantee that every partial dependency combination will start: the configuration's bean methods also reference Spring Cloud AWS and Jackson types. Other configurations, including the Feign tracing configuration and several web configurations, have no matching `@ConditionalOnClass` guard. Specify and test the intended module combinations for the new library.

## Exact compatibility notes

Preserve these behaviors even where a different design might appear attractive:

1. **Region rules:** Use the exact host-suffix matching and normalization in `Region.java`. Unknown hosts resolve to `EU`, while `default.region` and `common.region` default to `AE`.
2. **Response shapes and quirks:** Keep `RestApiResponse`, `ApiError`, both pagination metadata types, and the separate top-level `FieldError` DTO. Keep the fixed success message in `success(String message, ...)` and the ignored `code` argument in `ApiErrorResponseBuilder`. The configurable default error code is stored in a static field by `DefaultErrorCodeProvider`.
3. **HTTP status choices:** Preserve 400 for `RateLimitException` and `ResourceInUsageException`, 503 for detected database failures, 409 for the specified optimistic-locking failure, and the other mappings in F-04–F-06. The advice has distinct catch-all methods for runtime versus other exceptions.
4. **SNS outcomes:** Keep raw string payloads, JSON for other payloads, a message group ID on every publish, 10-entry batches, UUID batch IDs, and warning-only handling for partial batch failures. Missing topic/region lookup fails before the publish exception wrapper.
5. **SQS handling:** Keep manual acknowledgement, the JSON/string converter, non-strict content-type matching, and an asynchronous error handler that logs and returns a completed future. The library itself does not define listeners or acknowledgement calls.
6. **S3 behavior:** Keep `exists` returning false only for `NoSuchKeyException`, the streaming download result and metadata, and a presigned GET URL. Keep SDK failures propagating; the library adds no size, expiry, retry, encryption, or retention policy.
7. **Tracing and logging:** Keep the AWS/B3 header precedence, generated IDs, MDC and Log4j context cleanup, `X-B3-Sampled: 1`, request query/payload/header logging, the configured payload cap, and the absence of redaction.
8. **AWS client lifecycle:** Keep S3/SNS clients lazy and cached by AWS region; rebuild detected closed clients. Keep S3 presigners lazy and cached without a closed-resource check. Keep the default SQS client bean's startup construction when the configuration applies.
9. **Persistence behavior:** Keep the exact JPA/Hibernate field types, annotations, `is_deleted` filter, defaults, and ID-based equality. The library does not perform the soft-delete update itself.
10. **Classpath behavior:** Keep the class conditions and missing-bean conditions in the activation table. Do not assume a classpath guard exists on the shared web, Feign, tracing, logging, or startup resource logger components.

## Source coverage

Every production Java class has a home in F-01–F-17:

| Source area | Production classes | Feature IDs |
| --- | --- | --- |
| `config` | `AwsResourceLogger`, `AwsS3Properties`, `AwsSnsProperties`, `AwsSqsConfig`, `AwsSqsProperties`, `FeignTracingConfig`, `LocaleResolverConfig`, `MessageSourceConfig`, `TracingConfig` | F-07, F-09, F-11, F-13–F-16 |
| `constant` | `ResponseCode` | F-02 |
| `entities` | `BaseEntity` | F-08 |
| `enums` | `Region` | F-01 |
| `exceptions` | `ApiErrorResponseBuilder`, `BadRequestException`, `BaseException`, `ConflictException`, `DuplicateResourceException`, `ForbiddenException`, `GlobalExceptionHandler`, `InternalSeverErrorException`, `InvalidTokenException`, `NotFoundException`, `RateLimitException`, `ResourceInUsageException`, `UnAuthorizedException` | F-04–F-06 |
| `filter` | `AwsXRayTracingFilter` | F-15 |
| `logging` | `LoggingConfig` | F-17 |
| `response` | `ApiError`, `ApiPaginatedResponse`, `FieldError`, `MetaData`, `RestApiResponse` | F-02–F-05 |
| `service` | `PublisherService`, `S3BucketResolver`, `S3Service`, `SnsPublisher`, `SnsTopicResolver`, `StorageService` | F-09–F-13 |
| `util` | `DefaultErrorCodeProvider`, `RegionHelper` | F-01, F-02 |

The six shared message bundles (base, Arabic, German, French, Polish, and Russian) belong to F-07; Maven packaging and dependency scopes are described in the integration contract. Existing tests cover region parsing, locale setup, message resolution, and selected exception handling. AWS, storage, tracing, and request logging behavior is documented from source and has no repository tests, so add parity tests for those acceptance criteria during the rewrite.
