###
Suppose you have a pattern like
User has_many :emails
(where one of the email acts as a :primary email)

You can use confirmable option in the following way.
In your User model use

    devise :confirmable, ...
