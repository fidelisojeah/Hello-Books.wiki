## How do I contribute?

You can contribute by forking the project, working on it and raising a pull request

## A ```5XX``` error is always thrown when I try to authenticate or work with any endpoint after forking

This is usually happens when there is an issue with your server-side, to fix:
- Ensure you have your ```.env``` file and it's content are as specified in the readme
- Ensure you have postgres running and your server connected to it
- Ensure your server is running

## How do I edit a book?

This can only be done by the admin

``` Sign in as an admin, 
the option to edit would be available to you
when you view the book
```

## I am viewing the book but I can't borrow

You might be signed in as an admin.
```
Sign out from that account and sign in as a regular user
```
_When this does not work_
It may be because the quantity of the book is not enough: which could happen
- if admin has made that book unavailable for borrow
- if all copies of the book are unavailable

# Common Limitations
## I can't seem to be able to change my membership

Yea, Because of timing, this was unavailable at this moment.
You could either:
- Wait till I have enough time to do this
- Do this for me and raise a Merge request (I would be eternally grateful)