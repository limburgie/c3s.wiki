## Basic usage

A contact form is just a basic HTML Form with a specific `action`, two required input elements that specify the sender and optional hidden elements for finetuning the form handling process.

```ftl
<form action="/submit" method="post">
    <label for="name">Your name</label>
    <input id="name" type="text" name="name" required/>

    <label for="email">Your email address</label>
    <input id="email" type="email" name="email" required/>

    <label for="feedback">Your feedback</label>
    <textarea id="feedback" name="feedback" required></textarea>

    <button type="submit">Send</button>
</form>
```

A form should always minimally contain the following elements:

 * The `action` of the form must always be `/submit`.
 * The `method` of the form must always be `post`.
 * There should be an input element with name `name`.
 * There should be an input element with name `email`.
 * There should be a submit button.

This HTML form will expose the sent field values as variables in the [email template](Form-email-templates) that belongs to the form that was first defined in the `c3s.json` file. The email itself will be sent to the mail settings that are provided in `c3s.json`.

## Extensions

Several extensions are possible when defining the form.

### Form parameter

Use a field with name `form` to redirect the form to a different form handler (and thus different email template).

```ftl
<form action="/submit" method="post">
    <input type="hidden" name="form" value="Contact"/>

    <label for="name">Your name</label>
    <input id="name" type="text" name="name" required/>

    <label for="email">Your email address</label>
    <input id="email" type="email" name="email" required/>

    <label for="feedback">Your feedback</label>
    <textarea id="feedback" name="feedback" required></textarea>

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
    <input id="name" type="text" name="name" required/>

    <label for="email">Your email address</label>
    <input id="email" type="email" name="email" required/>

    <label for="feedback">Your feedback</label>
    <textarea id="feedback" name="feedback" required></textarea>

    <button type="submit">Send</button>
</form>
```

In this case, the user is redirected to the `/thanks` page on successful form submission. If this field is left empty, the user is redirected to the homepage of the site.

### Recaptcha

Recaptcha is required by default. C3S uses Recaptcha v3 so use the following procedure to implement it in the site.

First, add the following javascript to the bottom of the page.
```
<script src="https://www.google.com/recaptcha/api.js"></script>
<script>
   function onSubmit(token) {
     document.querySelector("form").submit();
   }
</script>
```

Next, change the button in your form to the following:
```
<button class="g-recaptcha" 
        data-sitekey="reCAPTCHA_site_key" 
        data-callback="onSubmit" 
        data-action="submit">Submit</button>
```