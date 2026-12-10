---
id: users
title: Users and disabled accounts
sidebar_position: 3
---

# Users and disabled accounts

Administrators manage their organization's users under **Settings** → **Users** (**User
Management**). Every user has a status: **Active**, **Inactive** or **Suspended**.

## Taking someone's access away

Users can't be deleted in WMS. To stop someone from signing in, edit the user, set
**Status** to **Inactive** or **Suspended**, and save. From then on:

- They can't sign in on the web console, the mobile web console or the mobile app. The
  sign-in page says "Your account has been disabled. Contact your administrator."
- A session they already have open is signed out on its next page load, back to the
  sign-in page with the same message.
- API calls made with their account are refused.

Set the status back to **Active** and they can sign in again. The user's record and the
history of what they did are kept.

## Accounts that can't be disabled

These accounts can't be set to **Inactive** or **Suspended**; saving shows an error:

- your own account;
- the organization's owner and the built-in administrator accounts.

## Changing a user's password

When you edit a user, the dialog has **New password (optional)**. Enter a new password of
at least 6 characters and save, and the user signs in with it from then on. Leave it blank
to keep the current password.

The passwords of the organization's owner and the built-in administrator accounts can only
be changed by the owner or an administrator; anyone else gets an error on saving.

## Signing in to the mobile app with a phone number

On the sign-in page of the mobile web console and the mobile app (**Mobile Sign In**), the
**Email or phone** field takes either an email or the **Phone** saved on the user, followed
by the password. The web console's sign-in page still takes an email only.

- Only the digits of a number are compared, so spaces and dashes don't matter:
  "081-234 5678" and "0812345678" are the same number. No country code is added or
  removed, so type the number the way it's saved on the user.
- A wrong phone number or password shows "Incorrect account or password".

A phone number can belong to one user only, across all organizations. When you create a
user, edit one or edit your own profile, a number another user already has is refused on
saving. A user whose number was saved before this rule and is shared with someone else can
still be edited and saved as usual, but can't sign in with that number until one of the two
is changed to a different number.

## Permission changes

Roles have no **Delete Users** permission.
