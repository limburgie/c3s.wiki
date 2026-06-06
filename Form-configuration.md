## Contact forms in C3S

C3S supports a basic form (pun intended) of contact form handling. [Forms are written](Write-contact-form) as normal HTML forms in C3S' pages. Field values that are submitted through the form are available as template variables in [form email templates](Form-email-templates). Hidden form fields are used for finetuning form handling.

Submitting a form sends out 2 emails: one to the visitor who submits the form and one to the owner of the site. The visitor is identified by form fields that are filled out, the manager is configured in `c3s.json`.

## Configuration

To enable contact forms, we first have to configure it in `c3s.json`. There are two separate elements that need to be configured: general email settings and the forms themselves.

### Mail settings

This part of the `c3s.json` holds the configuration used to send emails from C3S. At the moment, three mail sender options are available:

* SMTP configuration
* Amazon SES
* Flexmail

The name of the sender is always the site's `name` which is also configured in `c3s.json`.

#### SMTP settings

This option assumes typical SMTP with authentication (Gmail, Postale, ...). The from address is always the `username`.

```json
{
    "mailSettings": {
        "type": "SMTP",
        "host": "mail.postale.io",
        "port": 587,
        "username": "me@mydomain.com",
        "password": "aabbcc"
    }
}
```

#### Amazon SES settings

In this case, the `username` and the `password` are respectively the access key and the secret key created in the IAM of AWS that has permissions to access the SES instance. The `fromAddress` needs to be configured as a verified sender in SES for the account. Optionally, the `host` can be added to indicate the region where the SES instance is present. The default region is `eu-west-3`.

```json
{
    "mailSettings": {
        "type": "SES",
        "fromAddress": "info@example.com",
        "username": "AKIA6LRJ3OB5D3OOIC57",
        "password": "n07RaJtbhg2s5e4s+HjROthCslQTjeWw/KKz9lr1",
        "host": "eu-west-1"
    }
}
```

#### Flexmail settings

In this case, the `username` and the `password` are respectively the account ID and the personal access token of your account. The `fromAddress` needs to be a verified sender in your Flexmail account.

```json
{
    "mailSettings": {
        "type": "FLEXMAIL",
        "fromAddress": "info@example.com",
        "username": "82914",
        "password": "1d2fc44d1cc3abb5c60c414935346b5dbf25ae01286772c024a1f2a8b77933f6"
    }
}
```

### Form definitions

A site can have multiple form definitions. Each form has a `name`, a `visitorEmail` and a `managerEmail`.

The name serves as the identifier of the form. In a contact form, the form name is transferred through a [hidden form field](Write-contact-form) so the form handler knows which mail template to use. This means you can have different forms in a C3S site that are handled through different email templates.

The `visitorEmail` and the `managerEmail` both have a `subject` and a `contents` field. The `subject` contains the subject of the mail. If there are [language bundle files](Localization#translatable-labels) defined, this field contains a resource key instead. The `contents` field links to a template file with a relative path, similar to the `contents` parameter of pages. These [template files](Form-email-templates) use the submitted form parameters to form an email.

```json
{
    "forms": [
        {
            "name": "Contact",
            "visitorEmail": {
                "subject": "Thank you for your feedback!",
                "contents": "mails/contact_visitor.ftl"
            },
            "managerEmail": {
                "subject": "There is new feedback for your website",
                "contents": "mails/contact_manager.ftl"
            }
        }
    ]
}
```