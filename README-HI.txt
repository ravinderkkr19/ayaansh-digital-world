AYAANSH DIGITAL WORLD – UPI MANUAL VERIFICATION

Is ZIP mein PhonePe, Paytm aur Google Pay ke liye common UPI intent button hain.
UPI ID: 8059390972@mbk
Amount: ₹20 per form.

IMPORTANT:
- QR code ke bina UPI ID se payment app khul sakti hai.
- UPI intent/app launch payment ka proof nahi hai.
- Customer UTR submit karega; admin apne bank/UPI app mein payment verify karke hi Approve kare.
- Approve ke baad admin ko 24-hour download URL milega; ise customer ko bhejein.
- Is version mein payment automatic verify nahi hota. UTR fake ho sakta hai, isliye manual checking zaroori hai.

CLOUDFLARE SETUP:
1. Cloudflare Dashboard > Workers & Pages > Create > Pages > Direct Upload.
2. ZIP extract karke project folder upload/deploy karein. Build output directory: public.
3. D1 database banayein, database ID ko wrangler.toml mein paste karein.
4. D1 console mein schema.sql ka SQL run karein.
5. R2 bucket `ayaansh-pdfs` banayein.
6. Pages project Settings > Functions > D1 database bindings mein binding name DB select karein.
7. R2 bucket binding mein binding name FILES select karein.
8. Settings > Variables and Secrets mein ADMIN_PASSWORD naam ka secret banayein aur strong password set karein.
9. Redeploy karein.
10. Admin: https://YOUR-SITE.pages.dev/admin.html

SECURITY:
- Admin password kisi ko na dein.
- UTR verify kiye bina Approve na karein.
- Real customer payments se pehle test payment karein.
- Production ke liye rate limiting, duplicate UTR checks, privacy notice aur proper audit logs add karna recommended hai.
