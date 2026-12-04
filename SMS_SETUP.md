# SMS setup (Twilio)

Twilio is linked through Lovable connectors. Phone verification codes use the Twilio Verify service "Cleanism" and work without buying a number.

Manual steps for reminder texts:
1. Twilio Console → Phone Numbers → Buy a number (or create a Messaging Service).
2. US traffic: complete A2P 10DLC brand + campaign registration, or toll-free verification.
3. Add project secrets: `TWILIO_AUTH_TOKEN` (Console → Account info; used only to check webhook signatures) and `TWILIO_PHONE_NUMBER` or `TWILIO_MESSAGING_SERVICE_SID`.
4. On the number/Messaging Service set:
   - Incoming message webhook (POST): https://cleanism.app/api/public/sms/inbound
   - Status callback (POST): https://cleanism.app/api/public/sms/status
5. Turn on SMS Pumping Protection and limit SMS Geo Permissions to the countries you serve.
6. Test with your own verified number from Profile → Reminders → Text reminders.
