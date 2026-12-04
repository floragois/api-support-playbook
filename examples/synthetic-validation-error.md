# Synthetic Example: API Validation Error

This fictional example is for a professional portfolio. It does not represent a real customer, company, or production API.

## Customer report

A customer reports that a payment creation request returns a validation error in the sandbox environment.

## Safe intake

- Environment: Sandbox
- Method: `POST`
- Endpoint: `/v1/payments`
- HTTP status: `400`
- Request ID: `req_synthetic_7f21`
- Error: `Required field missing`
- Impact: The customer cannot complete a test payment flow.

No API key, token, personal data, or real payment information is included.

## Triage

1. Confirmed the customer was testing in the sandbox environment.
2. Asked for a sanitized request body and the exact error response.
3. Compared the field names with the public API documentation.
4. Identified that a required field was absent from the sample request.
5. Shared the documentation reference and asked the customer to retry with the required field.
6. Documented the interaction and offered to review the next sanitized response if the issue continued.

## Customer update

> The response indicates that a required field is missing from the request. Please compare your sandbox request with the required fields in the API documentation and retry without sharing your API key or other credentials. If it still fails, send me the new request ID and sanitized error response so I can continue investigating.
