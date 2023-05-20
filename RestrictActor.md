## `RestrictActor`: Couple letters to actors.


### Introduction

With `SelectActor` we are able to receive messages from a limited
set of actors. However, any actor of that set can send any of
the defined messages. In real world applications this is not what is
happening. It would be better if we are able to restrict where
the letters are coming from on the receiving side per actor. `RestrictActor`
is exactly made for that purpose. It allows you to restrict the types
of the letters, for each origin, based on the type (not instance).
Let's see how we can define that with an example.

### Chatbot that produces random texts on request.

In this example we build a chatbot. After you have applied for an
account (this may be refused) you can login with name and password
to receive some random text. A completely useless application, but
it will serve the purpose of illustration the workings of the
`RestrictActor`.

In this example we have four actors and a console.
<p align="center">
 <img src="https://github.com/devlaam/Leucine/wiki/images/ChatGRT.svg">
</p>

$\textcolor{red}{\mbox{\scriptsize{}TO BE COMPLETED}}$
