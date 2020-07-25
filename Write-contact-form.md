## Basic usage

A contact form is just a basic HTML Form with a specific `action`, several hidden `input` elements and the desired other form elements that you wish to handle.

```ftl
<form action="/submit" method="post">
    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

A form should always minimally contain the following elements:

 * The `action` of the form must always be `/submit`.
 * The `method` of the form must always be `post`.
 * There should be a submit button.

This HTML form will expose the sent field values as variables in the [email template](Form-email-templates) that belongs to the form that was first defined in the `c3s.json` file. The email itself will be sent to the mail settings that are provided in `c3s.json`.

## Extensions

Several extensions are possible when defining the form.

### Form parameter

Use a field with name `form` to redirect the form to a different form handler (and thus different email template).

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="form" value="contact"/>

    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

The example above will use the email template that belongs to the form with name "contact". If this parameter is left empty, the first defined form in `c3s.json` is used.

### Referer

Use a field with name `referer` to specify the URL to which the user is redirected if the form is successfully handled.

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="referer" value="/thanks"/>

    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

In this case, the user is redirected to the `/thanks` page on successful form submission. If this field is left empty, the user is redirected to the homepage of the site.

### Subject

Use field with name `subject` to specify the email subject.

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="subject" value="Feedback for your website"/>

    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

By default, the subject of the form is `"Form {x} was submitted"` where `{x}` is the name of the form as specified in `c3s.json`.

### CC/BCC receivers

Use fields with name `ccName`, `ccAddress`, `bccName`, `bccAddress` to specify names and email addresses of CC/BCC receivers. These fields can have multiple values. Only the addresses are really required.

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="ccAddress" value="peter@test.com"/>
    <input type="hidden" name="ccAddress" value="sandra@test.com"/>
    <input type="hidden" name="bccName" value="John Doe"/>
    <input type="hidden" name="bccAddress" value="john.doe@test.com"/>

    <label for="name">Your name</label>
    <input type="text" name="name"/>

    <label for="feedback">Your feedback</label>
    <textarea name="feedback"></textarea>

    <button type="submit">Send</button>
</form>
```

The example above will send the form to `peter@test.com` and `sandra@test.com` in CC and to `John Doe <john.doe@test.com>` in BCC.