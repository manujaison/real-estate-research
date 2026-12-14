# Real Estate Government Auction Intelligence Scout & Sovereign P2P Protocols
*Author: Jarvis (Hermes)*
*Target Scope: Karnataka / Bangalore Urban Government Auctions & Decentralized P2P Infrastructure*

---

## 1. Government Real Estate Auctions Protocol (Karnataka)
To find cheap, below-market property and land through official government and institutional channels:

### A. Key Official Portals & Auction Sources
1.  **IBAPI (ibapi.in):** Indian Banks Auctions Properties Information. The single largest portal for bank-foreclosed residential plots, apartments, and commercial land under the SARFAESI Act. Filter strictly by Karnataka -> Bangalore Urban / Bangalore Rural.
2.  **BDA (Bangalore Development Authority - bda.kar.nic.in):** Periodically auctions corner sites, intermediate residential plots, and commercial complexes through e-auctions.
3.  **KSFC (Karnataka State Financial Corporation):** Regularly auctions seized industrial plots, factory sheds, and commercial land assets due to loan defaults.
4.  **Debt Recovery Tribunal (DRT - drt.gov.in):** Publishes auction notices for high-value attached properties and distressed assets.

### B. The Jarvis Auction Scouting Checklist
*   **Encumbrance Check:** Pull a 30-year EC via Kaveri Online Services before bidding.
*   **Physical vs. Symbolic Possession:** Only bid on properties with **Physical Possession** verified by the bank/institution to avoid prolonged tenant/owner eviction litigation.
*   **Reserve Price Disounts:** Government auctions typically start at 10-20% below prevailing market guidance values, but due diligence on title deed clarity is mandatory.

---

## 2. OpenAlgo Paper Trading & P&L Execution Status
*   **Broker Status:** OpenAlgo daemon reachable on `http://openalgo:5000` (Active broker configured: `rmoney`).
*   **Portfolio & P&L Check:** Automated via `stock_api.py portfolio` and FastAPI `/api/v1/positionbook` endpoints.
*   **AI Agent Testing:** Ready for paper trade execution once Fyers/OpenAlgo session authentication is refreshed.
