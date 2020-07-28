## Contact forms in C3S

C3S supports a basic form (pun intended) of contact form handling. [Forms are written](Write-contact-form) as normal HTML forms in C3S' pages. Field values that are submitted through the form are available as template variables in [form email templates](Form-email-templates). Hidden form fields are used for finetuning form handling.

Submitting a form sends out 2 emails: one to the visitor who submits the form and one to the owner of the site. The visitor is identified by form fields that are filled out, the manager is configured in `c3s.json`.

## Configuration

To enable contact forms, we first have to configure it in `c3s.json`. There are two separate elements that need to be configured: general email settings and the forms themselves.

### Mail settings

In this part of the configuration, the SMTP server is configured that is used to send emails from form submissions. The configuration assumes typical SMTP with authentication (Gmail, Postale, ...). Configure this in the root of your `c3s.json` file:

```json
{
    "mailSettings": {
        "host": "mail.postale.io",
        "port": 587,
        "username": "me@mydomain.com",
        "password": "aabbcc"
    }
}
```

The `username` is automatically also the sender of the emails. The name of the sender is the site's `name` which is also configured in `c3s.json`.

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