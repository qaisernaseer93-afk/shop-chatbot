# Shop Help Chatbot

## Summary

A simple FAQ chatbot for e-commerce stores that answers common customer questions about delivery, payment, returns and orders.

## Features

* Answers questions using keyword matching
* Quick buttons for common topics
* Understands some English and Roman Urdu words
* Sends customers to the team when it has no answer
* Works on mobile and desktop, in a single file

## How to use

1. Open `index.html` in a web browser.
2. Type a question or tap a topic button.

## How to customise

Open `index.html` in a text editor and change:

* `SHOP`: your store name
* `CONTACT`: your WhatsApp or phone number
* `FAQ`: your keywords and answers

The delivery, payment and return details in the file are examples. Replace them with your own policies.

## Add it to your website

```html
<iframe src="https://YOUR-USERNAME.github.io/shop-chatbot/" width="380" height="560" style="border:0"></iframe>
```

## Limitations

* It does not use generative AI; answers are written in advance
* It cannot check real order status
* It may miss questions that use unfamiliar words or spellings

## Next steps

* Connect an AI model through a secure backend
* Link it to the store system for order tracking
* Save unanswered questions to improve the FAQ
