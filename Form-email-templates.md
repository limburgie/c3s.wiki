A submitted form always results in an email being sent to the site owner. The body of the email is constructed by the template file that was [configured](Form-configuration) in `c3s.json`:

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

## Form template variables

The following template variables are available in the form template:
 * `api`: instance of the Content API that can be used to query content from the remote content provider. See the [Content API](Content-API) page for more information.
 * `params`: a map of key-value pairs that contains the submitted form values. Both single valued and multivalued parameters can be retrieved.

## Example

Suppose we have the following form.

```html
<form action="/submit" method="post">
    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="email">Your email address</label>
    <input type="email" name="email"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

Then our email template could look something like this.

```ftl
<p>Hi there,</p>

<p>${params.name} left you some feedback on your website:</p>

<p><strong>"${params.feedback}"</strong></p>

<p>
    You can reach ${params.name} by the following email address:<br/>
    <a href="mailto:${params.email}">${params.email}</a>
</p>

<p>
    Have a nice day!<br/>
    C3S
</p>
```

This will result in an email with the placeholders being filled out.

Evidently, you can always use the `${api}` variable as well to query content from the content API into your emails as well, similarly to how [pages](Content-API) are constructed.