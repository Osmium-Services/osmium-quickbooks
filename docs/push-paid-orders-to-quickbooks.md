---
title: Push paid orders to QuickBooks
tags: quickbooks, accounting, invoice, orders, bookkeeping, oauth, push
page: admin/settings/quickbooks
---

**QuickBooks** connects your shop to your QuickBooks account. A **Push to QuickBooks** button on each paid order creates a sales invoice there. It creates a posted invoice.

## Set it up

1. In QuickBooks, create an app for your shop and note its ****Client ID** and **Client Secret****.
2. Open **QuickBooks Settings** and enter them. The **Redirect URI** shown must match the one on the QuickBooks app exactly, including the protocol and trailing slash.
3. Enter the **Sales item ID**, the ID of the QuickBooks product or service that income is booked to. New companies have Services as ID 1.
4. Enter a **Tax code ID** if your company is outside the US, for example the ID of 20.0% S in the UK. Leave it blank in the US.
5. Tick **Sandbox company** only if you are using development keys.
6. Enter the **Allowed company**: the exact name of the QuickBooks company that invoices may go to.
7. Press **Save Settings**, then connect. You are sent to QuickBooks to approve the connection.

Pushes are refused until the allowed company matches the connected one exactly, so an order can never go to the wrong account.

## Push an order

Open a paid order and press **Push to QuickBooks**. The invoice is posted in QuickBooks. Only a paid order can be pushed, and it cannot be undone from here.
