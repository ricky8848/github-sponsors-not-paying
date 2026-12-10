# GitHub Sponsors Not Paying? Here's How to Fix It

> If your GitHub Sponsors donations aren't showing up correctly, you might be affected by the December 2026 fee-swap bug. This guide shows you how to check and fix it.

## ⚠️ Symptom: GitHub Sponsors not paying correctly?

If you're seeing:
- Donations showing as only "processing fees"
- Personal-account donations paying $0
- Payouts much lower than expected

**You might be affected by the December 2026 fee-swap bug.**

## 🔍 How to check

1. **Export your transactions**: GitHub → Sponsors → Your activity → Export (CSV)
2. **Run the audit tool**:

```bash
git clone https://github.com/ricky8848/sponsor-guard.git
cd sponsor-guard
node bin/sponsor-guard.js your-transactions.csv
```

3. **Look for these codes**:
   - `FEE_SWAP` — Donation settled as only the fee
   - `ZERO_PAYOUT` — No payout recorded
   - `FEE_EQ_AMOUNT` — Fee equals donation amount

## 🛠️ How to fix

1. Note the affected line numbers from the audit
2. Open a [GitHub Support ticket](https://support.github.com)
3. Attach your transaction export
4. Cross-check against your bank statements
5. **Do NOT accept payouts as final** until reconciled

## 📚 Related resources

- [sponsor-guard](https://github.com/ricky8848/sponsor-guard) — Free audit tool
- [Fee-bug tracker](https://github.com/ricky8848/github-sponsors-fee-bug)
- [How to check payments](https://github.com/ricky8848/check-github-sponsors-payments)

## License

MIT © ricky8848

---

**Keywords**: github sponsors not paying, github sponsors payment problem, github sponsors bug fix, github sponsors money missing, sponsors donation not received


## 💝 支持这个项目 (Support This Project)

如果这个项目帮到了你，欢迎扫码支持开发者：

**支付宝 (Alipay):**
![支付宝收款码](payment-qrcodes/alipay.png)

**微信支付 (WeChat Pay):**
![微信收款码](payment-qrcodes/wechat.png)

*0% 平台手续费 - 直接支持开源开发者*
