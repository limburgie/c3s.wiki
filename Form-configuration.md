## Contact forms in C3S

C3S supports a basic form (pun intended) of contact form handling. [Forms are written](Write-contact-form) as normal HTML forms in C3S' pages. Field values that are submitted through the form are available as template variables in [form email templates](Form-email-templates). Hidden form fields are used for finetuning form handling.

The resulting email is always sent to the owner of the site, defined by the mail settings (see below). It is also possible to add CC/BCC copies.

## Configuration

To enable contact forms, we first have to configure it in `c3s.json`. There are two separate elements that need to be configured: general email settings and the forms themselves.

### Mail settings

In this part of the configuration, the SMTP server is configured that is used to send emails from form submissions. The configuration assumes typical SMTP with authentication (Gmail, Postale, ...). Configure this in the root of your `c3s.json` file:

```json
{
    "mailSettings": {
        "host": "mail.postale.io",
        "port": 587,
        "username": "me@test.com",
        "password": "aabbcc"
    }
}
```

### Form definitions

Form definitions are more or less similar to page definitions. Each form needs to have a `name` and a `mailTemplate`. The name serves as the identifier of the form. In a contact form, the form name is transferred through a [hidden form field](Write-contact-form) so the form handler knows which mail template to use. The `mailTemplate` parameter contains the relative path to the [email template](Form-email-templates) to be used for this form.

This means you can have different forms in a C3S site that are handled through different form email templates.

```json
{
    "forms": [
        {
            "name": "contact",
            "mailTemplate": "mail/thanks.ftl"
        }
    ]
}
```