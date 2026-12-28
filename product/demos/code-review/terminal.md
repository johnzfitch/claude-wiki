---
title: "Ultrareview in the terminal"
source_url: https://assets.claude.ai/brand/artifacts/product/code-review/terminal.html
description: "Demo shown on “Code Review”"
updated: 2026-12-28
---

# Ultrareview in the terminal

Play  
**Claude Code** v2.1.322  
Opus 5.5 · Claude Pro  
~/code/payments  
/code-review ultra

Ultrareview launched for feature/payment-retry → main (~5–15 min, runs in the cloud). The findings arrive here when it finishes.

⏺ Reviewing in the cloud. You can keep coding while it runs.

Rename CheckoutForm to PaymentForm  
⏺  
Update(src/checkout/PaymentForm.tsx)  
Added 6 lines, removed 6 lines  
✻ Perusing… (esc to interrupt)  
⏺ Cloud review completed  
⏺  
3 bugs found, all verified  
Important src/payments/retry.ts:48  
A retry can charge a customer twice  
Important src/payments/webhook.ts:112  
Events are saved before the signature check  
Nit src/payments/retry.ts:73  
The last attempt is logged as a success  
? for shortcuts 1 cloud session (↓ to manage)
