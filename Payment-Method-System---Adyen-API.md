## Payment Method System

This project aimes to test Adyen API - its payment flows and webhooks. I worked for an external stakeholder who wanted me to research into payment providers and after selecting Adyen, as the most suitable for him, test it and help him integrate it to his payment flow in his webshop.

### Ngrok set up
The test is performed locally using ngrok since Adyen requires a HTTPS endpoint that is publicly accessible to send webhook notifications. Ngrok is used to expose my local server via generated secure public URL. This allows effordless testing without the need to deploy to a live server.

<img width="48%" alt="1" src="https://github.com/user-attachments/assets/d2b455da-659f-485b-af7d-ea5d1463b72f" />
<img width="50%" alt="2" src="https://github.com/user-attachments/assets/0893d0ab-a436-41b7-8c49-b2000244e73c" />

### Webhooks

The webhook should be configured in the Adyen dashboard after signing in and logging into your developer account. The ngrok URL should be added to the webhook and an HMAC key should be generated to ensure secure request validation. This key is later added to the server (app.js in my case) to verify incoming webhook events. From the Adyen dashboard a sample payment can be triggered to confirm the connection between the configuered webhook and my server.

<img width="70%" alt="3" src="https://github.com/user-attachments/assets/0fbfa499-78cb-412c-b190-a1626e400183" />
<img width="29%" alt="5" src="https://github.com/user-attachments/assets/4d2d471d-1b61-4e1a-b647-51d69940d253" />
<img width="70%" alt="7" src="https://github.com/user-attachments/assets/9542aff6-8cab-481b-b0b2-bf78d3894211" />

### APIs

In this project I also set up Adyen APIs using generated API keys for client (for fronend integration) and server (for server-side authentication) via their dashboard. The frontend is using Adyen Drop-In UI to display payment methods based on the client's country and can change the language of the instructions for the client's better understanding.

<img width="49%" alt="9" src="https://github.com/user-attachments/assets/b007cdb5-97ec-408b-937c-ebedd9c46a65" />
<img width="50%" alt="10" src="https://github.com/user-attachments/assets/2b3249d2-71d6-44cc-82d5-7e196b496744" />


### Full flow
The app supports full payment flow testing, including dynamic country selection, secure webhook handling, and payment status verification. 


<img width="35%" alt="11" src="https://github.com/user-attachments/assets/d1df60ab-6377-449a-83f9-62edf91a7ab4" />
<img width="27%" alt="12" src="https://github.com/user-attachments/assets/25278642-7313-4a41-beb5-fdf67f884c3b" />
<img width="34%" alt="13" src="https://github.com/user-attachments/assets/7325519c-5280-448c-909c-2c67fbf70124" />
<img width="70%" alt="14" src="https://github.com/user-attachments/assets/ba3a98a0-57cf-48f4-8519-e5bbf37291ae" />






