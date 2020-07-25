A contact form is just a basic HTML Form with a specific `action`, several hidden `input` elements and the desired other form elements that you wish to handle.

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="form" value="contact"/>
    <input type="hidden" name="referer" value="/thanks"/>
    <input type="hidden" name="subject" value="Suggestion for website"/>
    <input type="hidden" name="fromName" value="Joe Bloggs"/>
    <input type="hidden" name="fromAddress" value="joe@test.com"/>
    <input type="hidden" name="toAddress" value="limburgie@gmail.com"/>

    <textarea name="cart"></textarea>

    <button type="submit">Submit</button>
</form>
```

A form should always contain the following elements:

 * The `action` of the form must always be `/submit`.
 * The `method` of the form must always be `post`.
 * The `referer` of the form is the URL to which the user is redirected if the form is successfully handled. This is an optional field. If left empty, the user is redirected to the home URL.
 * The `subject` of the form is the subject of the email that will be sent.
 * The `fromName` is the user readable name of the sender of the email. This is an optional field.
 * The `fromAddress` is the email address of the sender of the email. This is a required field. This must be an email address that is authorized to send emails through the [configured SMTP server](Form-configuration).