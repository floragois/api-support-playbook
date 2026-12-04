# API Support Triage Playbook

A customer-facing guide for collecting useful diagnostic details and coordinating API investigations in fintech support environments. This sample demonstrates support triage and escalation practices; it does not claim software development or access to an employer's systems.

## Purpose

Help customers and internal teams move from an unclear API report to a safe, actionable investigation. My role in this type of workflow is to gather details, perform initial checks, document findings, and coordinate with technical teams.

## 1. Gather safe diagnostic details

Ask for:

- Environment: sandbox or production
- API operation or endpoint and HTTP method
- Approximate timestamp and time zone
- HTTP status code and exact sanitized error message
- Request or correlation ID, if available
- Sanitized request and response examples
- Whether the issue is new, intermittent, or ongoing
- Whether one request, one account, or multiple customers are affected
- Expected behavior versus actual behavior
- Recent integration or configuration changes

Never ask customers to send API keys, access tokens, passwords, private keys, or unredacted personal or payment data.

## 2. Perform initial checks

- Confirm the customer is using the intended environment.
- Check that the endpoint and HTTP method match the published documentation.
- Review required fields and the exact error response without handling secrets.
- Confirm the timestamp, request ID, and scope of impact.
- Ask whether a sanitized request can reproduce the issue.
- Check the relevant status page or internal incident notice, if available.

## 3. Classify the response

- **400-level validation response:** Compare the sanitized request with documented required fields and formats.
- **401 or 403:** Confirm the intended environment and that the customer is following the documented authentication setup. Do not request credentials.
- **404:** Check the endpoint, resource reference, and environment.
- **429:** Capture request timing and rate-limit details; share only documented retry guidance.
- **500-level response or timeout:** Record request IDs and timestamps, check for a broader incident, and route to the technical team.
- **Unexpected business result:** Document the expected and actual behavior with a sanitized example; route to the product or operations team as appropriate.

## 4. Escalate with a clear handoff

Include:

- Customer or account reference
- Environment, endpoint, and method
- Timestamp and time zone
- HTTP status and sanitized error
- Request or correlation ID
- Expected versus actual behavior
- Reproduction steps and troubleshooting completed
- Customer impact and scope
- The specific question or action needed

## 5. Keep the customer informed

Explain what you verified, what team is reviewing the issue, and when you will provide the next update. Avoid guessing at root cause or promising a fix date before it is confirmed.

Example: “The request is returning a validation error in the sandbox environment. I’m checking the sanitized request details against the API documentation. Please do not send your API key or other credentials. If the issue continues, share the new request ID and sanitized response so I can continue the investigation.”

## Portfolio example

See [synthetic validation error](examples/synthetic-validation-error.md) for a fictional support case.
