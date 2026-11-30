# Chapter 26: Design a Payment System

## 1. Introduction

A payment system is a backend system responsible for transferring monetary value between customers, merchants, and financial institutions.

It is a fundamental component of modern e-commerce platforms such as Amazon, Shopify, and other online marketplaces.

A payment system handles:

- Receiving payments from customers
- Processing payment requests
- Managing payment status
- Recording financial transactions
- Maintaining merchant balances
- Sending payouts to sellers
- Handling failed and delayed payments
- Reconciling internal and external financial records

### Real-Life Example

A customer purchases a product worth $100 from an online marketplace.

The payment system:

1. Receives the customer's payment request.
2. Processes the credit card payment through a payment provider.
3. Records the financial transaction.
4. Updates the merchant's balance.
5. Transfers the money to the merchant during payout.

The payment system must ensure that the customer is not charged twice and that every transaction is accurately recorded.

---

## 2. Understand the Problem and Establish Design Scope

### Functional Requirements

#### Pay-in Flow

The system must receive money from customers on behalf of merchants.

Example:

A customer purchases a product for $50. The payment system collects the payment and records the amount owed to the merchant.

#### Pay-out Flow

The system must transfer money from the e-commerce platform to sellers.

Example:

A seller has earned $5,000 during the month. The payment system transfers the available balance to the seller's bank account.

#### Payment Tracking

The system must allow customers and merchants to check payment status.

Example:

A customer requests the status of payment `PAY-123`. The system returns `SUCCESS`, `FAILED`, or `PENDING`.

#### Reconciliation

The system must compare internal payment records with external payment provider and bank records.

Example:

The payment provider reports a successful $100 payment, but the internal ledger does not contain the transaction. Reconciliation detects the inconsistency.

### Non-Functional Requirements

- Reliability and fault tolerance
- Strong financial consistency
- Secure payment processing
- Protection against duplicate payments
- Accurate financial records
- High availability
- Support for retries and recovery
- Auditable transaction history

### System Assumptions

| Requirement | Assumption |
|---|---|
| Payment methods | Credit cards |
| Payment processing | Third-party PSP |
| Card data storage | Not stored directly |
| Currency | Single currency for initial design |
| Transactions | 1 million per day |
| Payouts | Supported |
| Reconciliation | Required |

### Back-of-the-Envelope Estimation

Daily transactions:

1,000,000 transactions/day

Average transactions per second:

1,000,000 / 86,400 ≈ 11.6 TPS

Approximately 12 transactions per second on average.

Peak traffic may be significantly higher than the average.

At this scale, database throughput is not the primary challenge. Correctness, reliability, and consistency are more important.

---

## 3. High-Level Architecture

### Main Components

#### 1. Payment Service

The Payment Service is the entry point for payment requests.

Responsibilities:

- Accept payment events
- Validate payment requests
- Create payment orders
- Coordinate payment execution
- Track payment status
- Perform risk checks
- Trigger ledger and wallet updates

#### 2. Payment Executor

The Payment Executor processes individual payment orders.

Responsibilities:

- Execute payment orders
- Communicate with the PSP
- Handle payment responses
- Manage retries
- Prevent duplicate payment execution

A single payment event may contain multiple payment orders.

#### 3. Payment Service Provider (PSP)

A PSP is a third-party company that processes payments.

Examples:

- Stripe
- Braintree
- Square

The PSP communicates with card networks and financial institutions to process payments.

#### 4. Card Schemes

Card schemes are organizations that provide the network infrastructure for card transactions.

Examples:

- Visa
- Mastercard

They facilitate communication between financial institutions involved in card payments.

#### 5. Ledger Service

The Ledger Service maintains an immutable financial record of money movements.

It records:

- Debits
- Credits
- Transaction references
- Account balances or balance changes

#### 6. Wallet Service

The Wallet Service maintains merchant balances.

It tracks how much money is available, pending, or owed to each merchant.

### High-Level Architecture

```text
                 Customer
                    |
                    v
             Payment Service
                    |
                    v
             Payment Executor
                    |
                    v
                   PSP
                    |
                    v
              Card Networks
                    |
                    v
             Financial Banks

Payment Service
       |
       +------> Ledger Service
       |
       +------> Wallet Service
       |
       +------> Message Queue
                     |
                     +----> Notifications
                     +----> Order Service
                     +----> Analytics
```

### Example

A customer pays $100.

The Payment Service creates a payment order.

The Payment Executor sends the request to the PSP.

After successful processing, the payment system records the transaction in the ledger and updates the merchant's wallet.

---

## 4. Pay-in Flow

Pay-in means receiving money from customers on behalf of merchants.

### Pay-in Workflow

1. Customer clicks the Place Order button.
2. The client sends a payment request to the Payment Service.
3. Payment Service stores the payment event.
4. Payment Service creates payment orders.
5. Payment Executor processes each payment order.
6. Payment Executor sends the payment request to the PSP.
7. PSP processes the credit card transaction.
8. PSP returns the payment result.
9. Payment Service updates the payment status.
10. Ledger records the financial transaction.
11. Wallet updates the merchant's balance.
12. Customer receives the payment status.

### Example

A customer purchases two products:

- Product A: $30
- Product B: $20

Total checkout amount: $50

The payment event contains two payment orders.

```text
Checkout Event: CHECKOUT-100

Payment Order 1:
Seller: SELLER-A
Amount: $30

Payment Order 2:
Seller: SELLER-B
Amount: $20
```

The payment system processes both payment orders and records the financial results separately.

---

## 5. Payment APIs

### Create Payment

```http
POST /v1/payments
```

Example request:

```json
{
  "buyer_info": {
    "buyer_id": "BUYER-123"
  },
  "checkout_id": "CHECKOUT-100",
  "payment_orders": [
    {
      "seller_account": "SELLER-001",
      "amount": "30.00",
      "currency": "USD",
      "payment_order_id": "PAY-001"
    },
    {
      "seller_account": "SELLER-002",
      "amount": "20.00",
      "currency": "USD",
      "payment_order_id": "PAY-002"
    }
  ]
}
```

The API creates a payment event and its associated payment orders.

Sensitive card details should be collected through a PSP-hosted page or secure tokenization flow rather than stored directly by the application.

### Get Payment Status

```http
GET /v1/payments/{payment_order_id}
```

Example:

```http
GET /v1/payments/PAY-001
```

Response:

```json
{
  "payment_order_id": "PAY-001",
  "status": "SUCCESS",
  "amount": "30.00",
  "currency": "USD"
}
```

### Idempotency Header

```http
Idempotency-Key: PAY-001
```

The same key should produce the same logical payment result when the request is repeated.

---

## 6. Payment Database Design

Payment systems generally prioritize strong consistency and transactional guarantees over raw database throughput.

A traditional relational database such as PostgreSQL or MySQL is a suitable choice.

### Why SQL?

- ACID transactions
- Strong consistency
- Foreign key constraints
- Unique constraints
- Reliable transaction management
- Mature administration tools
- Proven use in financial applications

### Payment Events Table

A payment event represents a complete checkout operation.

```text
payment_events

checkout_id          PRIMARY KEY
buyer_id
total_amount
currency
payment_status
created_at
updated_at
```

A checkout may contain multiple payment orders.

### Payment Orders Table

A payment order represents an individual payment to a merchant.

```text
payment_orders

payment_order_id     PRIMARY KEY
checkout_id          FOREIGN KEY
buyer_account
seller_account
amount
currency
payment_order_status
psp_reference
ledger_updated
wallet_updated
created_at
updated_at
```

### Payment Order Status

```text
NOT_STARTED
     |
     v
EXECUTING
     |
     +------> SUCCESS
     |
     +------> FAILED
     |
     +------> PENDING
```

A pending payment may later become successful or failed.

Terminal states should not be changed arbitrarily. Refunds and reversals should be represented as separate financial operations.

### Important Database Considerations

- Use unique payment order IDs.
- Store payment provider references.
- Use foreign keys between payment events and payment orders.
- Use transactions for related database updates.
- Maintain timestamps for auditing.
- Avoid deleting financial transaction records.

### Monetary Values

Floating-point numbers should not be used for financial calculations because they can introduce precision errors.

For example:

```text
0.1 + 0.2 != 0.3
```

A safer approach is to store money in integer minor units.

Example:

```text
$10.50 = 1050 cents
```

Alternatively, use an exact decimal type with appropriate precision.

---

## 7. Double-Entry Ledger System

Double-entry accounting is a fundamental concept in payment systems.

Every financial transaction creates at least two entries:

- Debit
- Credit

The total debits and credits must balance.

### Example

A customer pays $100 to a merchant.

| Account | Debit | Credit |
|---|---:|---:|
| Customer account | $100 | |
| Merchant payable account | | $100 |
| Total | $100 | $100 |

The sum of all ledger entries for a transaction must be zero when using signed accounting entries.

### Example with Platform Fee

Suppose:

- Customer pays $100
- Platform fee is $5
- Merchant receives $95

Ledger entries:

| Account | Debit | Credit |
|---|---:|---:|
| Customer payment clearing | $100 | |
| Merchant payable | | $95 |
| Platform revenue | | $5 |

Total debit = Total credit = $100.

### Why Double-Entry Accounting?

- Provides financial traceability
- Detects accounting inconsistencies
- Supports auditing
- Prevents unexplained money movements
- Helps reconcile balances

### Important Principle

The ledger should be append-only.

If a transaction needs correction, create a compensating transaction instead of modifying or deleting the original financial record.

---

## 8. Wallet Service

The Wallet Service maintains merchant balances.

A wallet may contain:

- Pending balance
- Available balance
- Reserved balance
- Paid-out balance

### Example

A merchant receives $500 in successful payments.

```text
Pending Balance:   $500
Available Balance: $0
```

After the payment becomes eligible for payout:

```text
Pending Balance:   $0
Available Balance: $500
```

After a payout:

```text
Available Balance: $0
Paid Out:          $500
```

The wallet is used for balance queries, while the ledger remains the authoritative financial record.

Wallet balances should be derived from or reconciled against ledger entries.

---

## 9. Hosted Payment Page

A hosted payment page is a secure payment form provided by the PSP.

It allows customers to enter their payment details directly into the PSP's environment.

### Benefits

- Reduces exposure to sensitive card data
- Simplifies payment integration
- Reduces PCI DSS compliance scope
- Provides support for authentication flows
- Allows PSPs to manage card security

### Hosted Payment Page Workflow

1. Customer clicks Checkout.
2. Client sends payment order information to Payment Service.
3. Payment Service creates a payment registration with the PSP.
4. PSP returns a payment token.
5. Payment Service stores the token.
6. Customer is redirected to the PSP-hosted payment page.
7. Customer enters card details.
8. PSP processes the payment.
9. Customer is redirected back to the application.
10. PSP sends a webhook containing the payment result.
11. Payment Service updates the payment status.

### Example

The PSP returns:

```json
{
  "payment_token": "TOKEN-123",
  "redirect_url": "https://psp.example/checkout/TOKEN-123"
}
```

The application redirects the customer to the hosted page.

The payment token identifies the payment registration but is not the customer's actual card number.

---

## 10. Pay-out Flow

Pay-out means transferring money from the e-commerce platform to merchant bank accounts.

### Pay-out Workflow

1. Calculate the merchant's available balance.
2. Create a payout request.
3. Validate merchant account details.
4. Send the payout request to a bank or payout provider.
5. Track the payout status.
6. Record the financial transaction in the ledger.
7. Update the merchant wallet.
8. Notify the merchant.

### Example

A merchant has an available balance of $1,000.

The system creates a payout request:

```text
Payout ID: PAYOUT-100
Merchant: SELLER-001
Amount: $1,000
Status: PENDING
```

After the payout provider confirms the transfer:

```text
Status: SUCCESS
```

### Important Considerations

- Validate bank account details.
- Prevent duplicate payouts.
- Handle failed bank transfers.
- Maintain payout history.
- Follow regulatory and compliance requirements.
- Support payout reconciliation.

A payout should not be considered successful merely because the payout request was accepted. The system must track the actual transfer result.

---

## 11. PSP Integration

A payment system can integrate with financial institutions in different ways.

### Direct Integration

The company connects directly to banks or card networks.

This approach requires significant infrastructure, financial agreements, compliance, and operational investment.

It is generally suitable for large companies that can justify the cost.

### PSP API Integration

The application sends payment requests to the PSP through an API.

The PSP processes the transaction and returns the result.

### Hosted Payment Page Integration

The customer enters payment information on the PSP's hosted page.

This approach reduces direct handling of sensitive payment information.

### Example

A payment service sends:

```json
{
  "payment_order_id": "PAY-001",
  "amount": "100.00",
  "currency": "USD"
}
```

The PSP processes the payment and returns a transaction reference.

The payment order ID should be used as an idempotency key where supported.

---

## 12. Reconciliation

Reconciliation is the process of comparing financial records from different systems to identify inconsistencies.

Payment systems need reconciliation because communication between services and external providers can fail.

### Reconciliation Sources

- Internal payment database
- Payment provider records
- Ledger
- Wallet
- Bank settlement reports

### Reconciliation Workflow

1. PSP generates a settlement report.
2. Payment system downloads the report.
3. Internal payment records are compared with PSP records.
4. Ledger and wallet balances are compared.
5. Mismatches are identified.
6. Known mismatches are corrected automatically where safe.
7. Unclassified mismatches are investigated by the finance team.

### Example

Internal system:

```text
Payment ID: PAY-001
Amount: $100
Status: SUCCESS
```

PSP settlement report:

```text
Payment ID: PAY-001
Amount: $100
Status: SUCCESS
```

The records match.

Now suppose the internal system shows $100, but the PSP reports $90.

The reconciliation system detects the amount mismatch and raises an alert.

### Types of Mismatches

1. Classifiable and automatically correctable
2. Classifiable but requiring manual correction
3. Unclassifiable and requiring investigation

Reconciliation is essential for maintaining financial accuracy.

---

## 13. Handling Payment Processing Delays

Some payments take longer than expected.

Possible reasons:

- Fraud review
- 3D Secure authentication
- Additional customer verification
- PSP processing delays
- Bank response delays

### Handling Strategy

- Keep the payment in a pending state.
- Wait for a PSP webhook.
- Poll the PSP API when webhooks are unavailable.
- Provide a payment status page.
- Notify the customer when the payment completes.

### Example

A customer pays using a card that requires 3D Secure authentication.

The payment status becomes:

```text
PENDING
```

The customer completes authentication.

The PSP sends a webhook:

```text
payment.status = SUCCESS
```

The Payment Service updates the payment order.

---

## 14. Communication Between Internal Services

There are two main communication patterns.

### Synchronous Communication

Services communicate through request-response mechanisms such as HTTP.

Example:

```text
Payment Service
      |
      v
Ledger Service
      |
      v
Response
```

#### Advantages

- Simple to implement
- Immediate response
- Easy to understand

#### Disadvantages

- Tight coupling
- Longer request latency
- Failure of one service may affect the entire request
- Limited buffering during traffic spikes

### Asynchronous Communication

Services communicate through messages or events.

Example:

```text
Payment Service
      |
      v
Message Queue
      |
      +----> Ledger Service
      |
      +----> Wallet Service
      |
      +----> Notification Service
```

#### Advantages

- Better failure isolation
- Supports traffic buffering
- Services can process independently
- Easier to scale consumers

#### Disadvantages

- More complex architecture
- Eventual consistency
- Duplicate message handling required
- Requires monitoring and recovery mechanisms

### Single Receiver vs Multiple Receivers

#### Single Receiver

A message is processed by one consumer from a consumer group.

Useful for distributing work.

Example:

Multiple payment executor workers process payment orders from a queue.

#### Multiple Receivers

A payment event is delivered to multiple independent subscribers.

Useful when one payment triggers multiple side effects.

Example:

`PaymentSucceeded` is consumed by:

- Ledger Service
- Wallet Service
- Notification Service
- Order Service

---

## 15. Handling Failed Payments

Payment failures must be handled carefully because money may already have moved externally.

### Retry Queue

Payments that can be retried are placed in a retry queue.

Example:

A PSP temporarily returns a network error. The payment is scheduled for another attempt.

### Dead-Letter Queue

Payments that cannot be processed after the retry limit are moved to a dead-letter queue.

Example:

A payment repeatedly fails because of an invalid request. The payment is moved to the dead-letter queue for investigation.

### Payment State Tracking

The system should track the current state of every payment.

This helps determine whether a payment should be retried, cancelled, or investigated.

### Important Rule

Do not automatically retry every payment failure.

A timeout may mean the PSP processed the payment but the response was lost.

The system should first check the payment status using the PSP reference or idempotency key.

---

## 16. Exactly-Once Processing and Idempotency

Distributed systems cannot generally guarantee literal exactly-once execution across independent services and external providers.

Instead, payment systems aim for effectively-once financial outcomes using:

- At-least-once delivery
- Idempotent operations
- Unique transaction identifiers
- Durable state
- Reconciliation

### At-Least-Once Delivery

The system retries a message until it is successfully processed.

However, the same message may be delivered multiple times.

### Idempotency

An operation is idempotent if repeating it produces the same logical result as performing it once.

Example:

```text
Request 1:
Idempotency-Key: PAY-001

Request 2:
Idempotency-Key: PAY-001
```

Both requests refer to the same payment operation.

The system returns the existing payment result instead of creating another charge.

### Database Implementation

A unique constraint can enforce idempotency.

```sql
CREATE TABLE payment_orders (
    payment_order_id VARCHAR(100) PRIMARY KEY,
    amount DECIMAL(12, 2),
    status VARCHAR(30)
);
```

When a duplicate payment order ID is received, the database rejects the duplicate insert.

The application retrieves and returns the existing payment order.

### PSP Idempotency

The same idempotency key should be forwarded to the PSP.

This protects against duplicate charges when the application retries a payment request.

### Retry Strategies

- Immediate retry
- Fixed interval retry
- Incremental interval retry
- Exponential backoff
- Cancellation after retry limit

### Exponential Backoff Example

```text
Attempt 1: Immediately
Attempt 2: After 1 second
Attempt 3: After 2 seconds
Attempt 4: After 4 seconds
Attempt 5: After 8 seconds
```

A maximum retry limit and jitter should be used to avoid excessive retries and synchronized traffic spikes.

The server may also provide a `Retry-After` header.

---

## 17. Consistency

A payment lifecycle involves multiple stateful services:

- Payment Service
- PSP
- Ledger
- Wallet

Communication between these services can fail.

### Eventual Consistency

The system allows services to temporarily have different states but ensures that they eventually converge.

Example:

The PSP reports a successful payment, but the Wallet Service is temporarily unavailable.

The payment remains successful at the PSP while the wallet update is retried.

Eventually, the wallet is updated.

### Strong Consistency

For critical payment state transitions, strong consistency is important.

A relational database transaction can ensure that related database changes happen atomically.

### Replication Lag

When a database uses replicas, changes may take time to propagate.

A user may read stale payment information from a replica.

### Mitigation

- Read critical payment status from the primary database.
- Use replicas for non-critical queries.
- Monitor replication lag.
- Use consensus-based systems when stronger distributed consistency is required.

Examples of distributed databases include CockroachDB and YugabyteDB.

### Important Principle

Database transactions cannot atomically commit changes across an independent PSP, Ledger Service, and Wallet Service.

Use durable events, idempotent consumers, retry mechanisms, and reconciliation to recover from partial failures.

---

## 18. Payment Security

Payment systems handle sensitive financial information and must be protected against multiple threats.

### HTTPS

Protects communication between clients, services, and external providers.

### Encryption

Sensitive data should be encrypted at rest and in transit.

### Tokenization

Replace card details with payment tokens.

The application should avoid storing actual card numbers or CVV values.

### PCI DSS

PCI DSS is a security standard for organizations that store, process, or transmit payment card data.

Using a PSP-hosted payment page can reduce the application's PCI compliance scope, but does not automatically eliminate all compliance obligations.

### Fraud Detection

Fraud detection may use:

- Address verification
- Card verification
- Transaction velocity
- Device information
- User behavior
- Risk scoring

### Rate Limiting

Protects payment endpoints against excessive requests and abuse.

### Data Loss Protection

Use:

- Database backups
- Replication
- Disaster recovery
- Data snapshots
- Monitoring and alerting

### Example

If an attacker repeatedly attempts payments using stolen cards, rate limiting and fraud detection can identify suspicious activity and block or review the transactions.

---

## 19. Monitoring and Alerting

A payment system needs monitoring for operational and financial correctness.

### Important Metrics

- Payment success rate
- Payment failure rate
- Pending payment count
- PSP response latency
- Retry queue size
- Dead-letter queue size
- Webhook processing failures
- Ledger-wallet mismatches
- Payout failures
- Reconciliation mismatches

### Example

If the payment success rate suddenly drops from 98% to 70%, the monitoring system should alert the engineering team.

The team can investigate whether the issue is caused by the PSP, internal services, or a deployment.

---

## 20. Additional Considerations

### Currency Exchange

A global payment system may support multiple currencies.

Currency conversion requires exchange rates, fees, and accurate accounting.

### Geography

Different countries may support different payment methods and regulations.

### Cash Payments

Some markets commonly use cash-based payment methods.

The system may need to support payment confirmation from local payment partners.

### Google Pay and Apple Pay

Digital wallets can be integrated through supported PSPs.

The application should still follow secure tokenization and payment processing practices.

### Refunds and Chargebacks

A complete payment system should support:

- Refund requests
- Partial refunds
- Chargebacks
- Dispute handling
- Reversal transactions

Refunds should be recorded as new financial operations rather than deleting the original payment.

---

## 21. Final System Design

```text
                    Customer
                       |
                       v
                Payment Service
                       |
                 Payment Database
                       |
                       v
                Payment Executor
                       |
                       v
                      PSP
                       |
                Card Networks
                       |
                       v
                Payment Result
                       |
                       v
                Payment Service
                       |
                 Message Queue
                  /         \
                 v           v
           Ledger Service  Wallet Service
                 |           |
                 v           v
             Ledger DB    Wallet DB
                 |
                 v
           Reconciliation
                 |
                 v
          Settlement Reports
```

### Final Design Principles

1. Use a PSP to process card payments.
2. Avoid storing sensitive card information.
3. Use a relational database for critical payment records.
4. Use unique payment order IDs and idempotency keys.
5. Maintain an immutable double-entry ledger.
6. Separate payment execution from payment coordination.
7. Use asynchronous communication for independent side effects.
8. Handle failures through retries and dead-letter queues.
9. Use webhooks and polling to track delayed payments.
10. Reconcile internal records with PSP and bank reports.
11. Use strong consistency for critical payment state.
12. Monitor financial correctness and operational health.

## Conclusion

A payment system is not simply an API that charges a credit card.

It is a distributed financial system that must guarantee accurate money movement, prevent duplicate charges, maintain reliable financial records, recover from failures, and reconcile internal data with external financial institutions.

The most important concepts are **idempotency, double-entry accounting, reconciliation, fault tolerance, and financial consistency**.
