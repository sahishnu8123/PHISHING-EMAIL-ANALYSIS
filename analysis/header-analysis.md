
# Email Header Analysis

I examined the headers of the selected email to understand where it came from and whether the sender could be trusted

## Sender Details

- Display name: BANCO DO BRADESCO LIVELO
- Email address: banco.bradesco@atendimento.com.br
- Subject: CLIENTE PRIME - BRADESCO LIVELO: Seu cartão tem 92.990 pontos LIVELO expirando hoje!
- Date: 19 September 2023

## Authentication Results

| Check - Result |
|---|---|
| SPF - temperror |
| DKIM - none |
| DMARC  - temperror |
| Composite - authentication - fail |

## Observations

- SPF returned a temporary error due to a DNS timeout
- DKIM showed that the message was not signed
- DMARC also returned a temporary error
- Microsoft composite authentication reported a failure
- The sending IP shown in the headers was 137.184.34.4
- The sending hostname identified itself as an Ubuntu VPS

## My Understanding

From this analysis, I understood that email headers can provide useful information about the sender and the server used to send a message. The authentication results raised concerns about this email

A temporary error does not necessarily mean authentication failed permanently, but the overall results are suspicious
