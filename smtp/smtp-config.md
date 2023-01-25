# Mail notifications

On any error, eventhos will notify by mail to the contract mail recipients or **SMTP_DEFAULT_RECIPIENT**

```text
SMTP_HOST=smtp.host.com
SMTP_PORT=587
SMTP_USER=user@company.com
SMTP_PASSWORD=*****
SMTP_SECURE=true
SMTP_TLS_CIPHERS=SSLv3
SMTP_DEFAULT_RECIPIENT=aaa@mail.com,bbb@mail.com
```