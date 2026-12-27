# Awesome-Global-Payment-Method-Orchestration

# Top Global Payment Method Orchestration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-PSP Routing, Local Payment Methods & Self-Hosted Orchestration Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Payment Method Orchestration**. These tools sit above payment processors and methods—giving merchants one integration to access cards, wallets, bank transfers, and local payment methods across markets, with the ability to route transactions, customize checkout by region or device, and add new methods without re-engineering .

**Examples** include Stripe Payment Methods, Primer, Spreedly, IXOPAY, Gr4vy, Adyen, Checkout.com, Rapyd, dLocal, Nuvei, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the gateway-framework layer**, though **global payment method coverage remains a commercial aggregation problem**. **payment (Go package)** provides a modular orchestration system with a `PaymentGateway` interface, `GatewayRegistry` for discovery, and a `payment_methods.json` source of truth—designed to be imported into other repositories . The gap versus SaaS is **pre-built processor integrations and local method certification**—Primer connects to 100+ payment methods through a single API , Spreedly supports cards, wallets, bank debits, and BNPL across dozens of gateways , and Gr4vy exposes 100+ method types in its API .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Primer](https://primer.io/)**  
  **Unified payments framework with 100+ payment methods through a single API**—connects once and activates methods via dashboard without code . **Key capabilities**: enable/disable methods per market, device, or customer segment; visual drag-and-drop Workflows for checkout logic; supports both direct and processor-linked payment methods . **Critical nuance**: payment method behavior varies by processor—iDEAL via Mollie redirects to Mollie's bank selection page, while iDEAL via Adyen lets developers build their own bank selection UI . **Best for**: platforms wanting to add multiple payment methods quickly without per-method integration work.

- **[Spreedly](https://www.spreedly.com/)**  
  **Payment orchestration with broad method and gateway coverage**—supports cards (Visa, Mastercard, Amex, Discover, JCB, UnionPay, and dozens of regional networks), wallets (Apple Pay, Google Pay, PayPal, Alipay, WeChat Pay, Venmo), bank debits (ACH, Bacs, SEPA, BECS, Pre-authorized debit in Canada), bank redirects, BNPL (Affirm, Afterpay/Clearpay, PayPal Credit), cash vouchers, and real-time payments . **Critical caveat**: **not all methods are supported across all gateways**—check with your gateway for specific method availability . **Best for**: merchants wanting a single vault and orchestration layer across multiple gateways—accepting that method coverage depends on your connected gateways.

- **[IXOPAY](https://www.ixopay.com/)**  
  **Payment orchestration platform with hosted checkout and digital wallets**—offers cards, digital wallets (Apple Pay, Google Pay), alternative payment methods (PayPal, local bank options), and payment method selection on hosted pages . **Checkout options**: customize the page to reflect your brand, present relevant methods without building the payment form yourself; iframe display supported depending on configuration . **Point-to-Point Encryption (P2PE)** available for in-person payments . **Best for**: merchants wanting a white-label checkout with method selection—accepting that available methods and flows depend on your providers and markets.

- **[Gr4vy](https://gr4vy.com/)**  
  **Cloud-native payment orchestration with 100+ method types**—API exposes method types including cards (credit, debit, prepaid), wallets (Apple Pay, Google Pay, PayPal, Venmo, Alipay, WeChat Pay), bank methods (ACH, Bacs, SEPA, Interac, PIX), BNPL (Affirm, Afterpay, Clearpay, Klarna, Sezzle, Zip), and local methods (iDEAL, Bancontact, BLIK, Giropay, Multibanco, OXXO, PayNow, UPI) . **Card network support**: Visa, Mastercard, Amex, Discover, JCB, UnionPay, and regional networks . **Best for**: developers wanting a modern orchestration API with broad method type enumeration—accepting that actual availability depends on connected providers.

- **[Adyen](https://www.adyen.com/)**  
  **Single-integration global payment platform with wide local method coverage**—supports cards (Visa, Mastercard, Amex, Discover, JCB, Diners, UnionPay, Carte Bancaire, eftpos Australia, Girocard, Maestro), wallets (Apple Pay, Google Pay, PayPal, WeChat Pay), bank methods (ACH Direct Debit, iDEAL, Trustly, PayTo, open banking), BNPL (Afterpay, Clearpay, Klarna), and local methods (Bancontact, Blik, MB Way, MobilePay, Multibanco, TWINT, Vipps) . **Marketplace support**: all listed methods are available for marketplaces . **Best for**: enterprises wanting a single provider with broad global and local method coverage—accepting that methods must be configured in your Customer Area.

- **[Checkout.com](https://www.checkout.com/)**  
  **Unified payments API with 20+ alternative payment methods**—Flow, Hosted Payments Page, and Payment Links all support cards, Apple Pay, Google Pay, AlipayCN, AlipayHK, Alma, Bancontact, Benefit, BLIK, Bizum, Dana, EPS, GCash, iDEAL, Klarna, Kakao Pay, KNET, MB WAY, MobilePay, Multibanco, Octopus, PayNow, PayPal (Pay Now and Pay Later), Przelewy24, QPay, SEPA Direct Debit, stc Pay, Swish, Tabby, Tamara, Touch 'n Go, TrueMoney, TWINT, Venmo, Vipps, and WeChat Pay . **Key capability**: adds new payment methods without any code and dynamically displays relevant methods based on customer device and region . **Best for**: merchants wanting a modern unified API with broad APM coverage and dynamic method display.

- **[Stripe Payment Methods](https://stripe.com/)**  
  **Card networks, wallets, BNPL, and local methods through one integration**—cards (Visa, Mastercard, Amex, Discover, JCB, Diners, China UnionPay, Cartes Bancaires), wallets (Apple Pay, Google Pay, PayPal, Stripe Link), BNPL, bank redirects (iDEAL, Bancontact, Przelewy24, EPS, BLIK, Multibanco, TWINT, PayNow), SEPA and bank debits . **How method selection works**: Stripe chooses which methods to show per buyer based on country, currency, amount, and device support—enable methods in Dashboard → Settings → Payment methods . **Critical nuance**: the plugin does not hard-code a payment method list—method availability is driven entirely by your Stripe Dashboard . **Best for**: Stripe merchants wanting broad method coverage without managing multiple PSPs—accepting that method availability is controlled by Stripe's per-buyer selection logic.

- **[Rapyd](https://www.rapyd.com/)**  
  **Global fintech-as-a-service with hundreds of payment methods**—supports Visa, Mastercard, Apple Pay, Google Pay, stablecoins, bank transfers, and popular eWallets for crypto exchanges and marketplaces . **Best for**: platforms needing broad global coverage including crypto on-ramps—accepting that complete method details require contacting Rapyd.

- **[dLocal](https://www.dlocal.com/)**  
  **Emerging markets payment platform with cards, bank transfers, cash, and wallets**—cards (Visa, Mastercard, Amex) with 3DS, installments, and network tokens; bank transfers (direct or redirect flow); cash payments via payment slips at convenience stores or banks; digital wallets (PayPal, Apple Pay, Google Pay) with tokenized payments . **Payment flows**: **direct flow** (payer completes payment without leaving the site—requires PCI-DSS compliance) vs. **redirect flow** (payer redirected to dLocal-hosted or third-party page—simplifies compliance) . **Best for**: merchants expanding into Latin America, Africa, and Asia—accepting that method coverage varies by country and flow type.

- **[Nuvei](https://www.nuvei.com/)**  
  **Gateway to 700+ payment solutions**—supports all credit cards plus 700+ alternative methods, bank transfers (ACH, RTP, FedNow, SEPA, SEPA Instant, Faster Payments, Interac), crypto and digital assets (100+ fiat currencies, 200+ cryptocurrencies, USDC on 14 blockchains), and stablecoin payments . **Crypto capabilities**: fiat on/off-ramp, turnkey crypto experience, zero fraud and chargeback risk for crypto payments . **Best for**: merchants wanting the broadest method coverage including crypto and stablecoins—accepting enterprise-scale onboarding.

## Open-Source GitHub Projects

- **[payment (Go package)](https://pkg.go.dev/module/payment)**  
  **Modular and extensible payment orchestration system** (v0.2.0)—follows a **gateway-based architecture** separating protocol-level concerns from domain logic, designed to be imported into other repositories . **Core components**: **PaymentGateway** interface (session creation, webhook parsing, real-time validation formatting); **GatewayRegistry** (discovery and lookup, configuration injection, sanitized metadata for UI); **PaymentRepository** (GORM persistence for `PaymentTransaction` records); **PaymentService** (high-level orchestrator coordinating gateway logic, database, and internal events); **HTTPHandler** (RESTful endpoints for public and internal use) . **Configuration**: `payment_methods.json` is the source of truth for available methods—each method has an ID, `is_active` flag, render info (display name, description, display order), and config (e.g., base URL) . **Integration pattern**: implement `PaymentGateway` per processor (e.g., LankaPay, GovPay), instantiate the registry with a factory map, and set up the orchestrator . **Best for**: Go developers wanting a modular orchestration framework with explicit gateway interfaces and a JSON-driven method registry—accepting that **you must implement each gateway integration yourself** .

### Additional Strong Open-Source Options

- **None identified beyond the `payment` Go package for dedicated payment method orchestration.** The search results do not surface other open-source projects with comparable gateway registry, method configuration, and orchestrator patterns.

**Frameworks for building custom systems**: **payment (Go package)** provides the most complete open-source orchestration foundation—a `PaymentGateway` interface for processor integrations, a `GatewayRegistry` for method discovery, and a `payment_methods.json` source of truth . **No open-source project provides pre-built gateway integrations**—you must implement each processor's `PaymentGateway` (session creation, webhook parsing, validation formatting) yourself . For **method coverage**, commercial orchestration platforms (Primer, Spreedly, Gr4vy) provide the certified integrations and local method knowledge that open-source frameworks require you to build .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Orchestration frameworks vs. managed orchestration platforms are distinct**: **payment (Go package)** is a **framework**—it provides the gateway interface, registry, and orchestrator pattern, but **you must implement each processor integration yourself** . **Primer**, **Spreedly**, **Gr4vy**, and **IXOPAY** are **managed orchestration platforms**—they provide pre-built integrations, certified method coverage, and dashboards for toggling methods on/off .
- **Method availability depends on your processors**: Spreedly explicitly states **not all methods are supported across all gateways**—check with your gateway for specific method availability . Primer notes that payment method behavior varies by processor—iDEAL via Mollie redirects to Mollie's bank selection page, while iDEAL via Adyen lets developers build their own bank selection UI . Stripe's method availability is driven entirely by your Stripe Dashboard—no hard-coded list .
- **Payment method ≠ processor**: A **processor** communicates with banks and handles refunds/cancellations; a **payment method** is the vehicle that collects and passes information to the processor (e.g., cards, Apple Pay, Klarna) . Some payment methods are themselves processors (PayPal, Klarna) .
- **dLocal distinguishes direct vs. redirect flows**: **Direct flow** requires PCI-DSS compliance—payer completes payment without leaving the site; **redirect flow** simplifies compliance by redirecting to a dLocal-hosted or third-party page . Verify flow requirements per method and market.
- **Nuvei's 700+ method claim includes crypto and stablecoins**: Supports all credit cards plus 700+ alternative methods, 100+ fiat currencies, 200+ cryptocurrencies, and USDC on 14 blockchains—verify which methods are relevant to your markets and whether crypto settlement fits your risk model .

---

**Made for payment engineers, platform architects, and developers evaluating global payment method orchestration infrastructure.**  
Let's be honest about the gap between open-source orchestration frameworks and commercial method coverage.
